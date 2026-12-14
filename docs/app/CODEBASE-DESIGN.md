# Codebase Design

**Status:** Agreed pre-implementation baseline, 2026-12-14. This document defines module ownership and interfaces, not a required folder scaffold. Create code and folders only as needed. Product behavior remains in [`CONTEXT.md`](CONTEXT.md); runtime/data flow in [`ARCHITECTURE.md`](ARCHITECTURE.md); SAW and fixed criteria in [`CONSTRAINT.md`](CONSTRAINT.md); evidence in [`KB-CONTRACT.md`](KB-CONTRACT.md); export content in [`EXPORT-CONTRACT.md`](EXPORT-CONTRACT.md). The concise decision index is [`DECISIONS.md`](DECISIONS.md).

## Design aim

Optimize for locality, testability, and future deployment portability—not maximum theoretical scale. A module earns its place when its small interface hides behavior that would otherwise spread across callers. Use the deletion test: if removing a module makes complexity reappear in multiple callers, it provides leverage; if not, it may be a pass-through.

## Module ownership

| Module | Owns | Small public interface / output | Must not own |
| --- | --- | --- | --- |
| `context` | Context extraction, clarification policy, confirmation inputs | Draft/confirmed context or unresolved result | Session persistence, provider SDK details |
| `candidates` | Candidate proposal validation, edits, overlap/reconciliation behavior | Candidate proposal/result | Knowledge-base file format, SAW |
| `assessments` | Per-candidate rubric and effort estimates, mapping, validation, batching | Assessment outcomes per candidate; partial failures remain item-scoped | SAW aggregation, UI state |
| `constraints` | Confirmed hard-constraint evaluation, eligibility, reasons, `needs_review`, overrides | Eligibility result per candidate with reasons and trace | Ranking, candidate mutation |
| `knowledge_base` | Static artifact loading, deterministic retrieval, record validation | `find_relevant_evidence(context, candidate?) -> EvidenceSet` | Prompt construction, candidate policy |
| `saw` | Pure deterministic normalization, weighting, score and rank calculation | Typed result or field/criterion validation failure | HTTP, AI, session state, persistence |
| `exports` | Canonical agent handoff document model/content | Canonical export document model | UI/session storage, provider calls |
| `session` (frontend) | Browser session state, intents, revision, freshness, invalidation, serialization/recovery | Read state, dispatch intent, accept matching action result, serialize/restore | Domain calculations, direct provider calls |
| `application` / orchestration | Per-action use-case sequencing and dependency coordination | Typed action result with revision, warnings, unresolved items, next-action metadata | Domain calculations, HTTP response types, UI view models |
| API routes | Request/response parsing, boundary schema validation, dependency assembly, result/error mapping | Stage-specific JSON action contract | Business rules, provider SDK calls, raw exception exposure |
| Frontend feature steps | Stage-specific interaction and rendering | Intent calls through session interface; action calls through API client | Duplicated domain rules or stale-state logic |
| API client | HTTP transport, JSON envelopes, request/session/action metadata | Typed success/error envelope | Session transition policy, retry loops |
| Configuration | Backend environment loading and validation | Typed runtime settings | Per-module direct environment reads |

Keep domain types with their owning modules. Share a type only when it is a genuine cross-module concept; do not create a monolithic `models.py`. Provider schemas stay private to adapters. Frontend types align with backend JSON contracts; code generation is optional only if it demonstrably reduces drift. Do not introduce a Python/TypeScript shared runtime package in V1.

## Dependency direction

```text
Frontend feature steps
  ├──> Session module ──> sessionStorage adapter
  └──> API client ──HTTP/JSON──> API routes
                                  └──> Application/orchestration
                                         ├──> Context / candidates / assessments
                                         ├──> Knowledge base
                                         ├──> Constraints ──eligible candidates──> SAW
                                         └──> Exports ──canonical document──> preview and ZIP adapters

Composition root ──assembles configuration, routes, application modules, and concrete adapters
```

Dependencies point inward from UI/API to orchestration, domain behavior, and adapters/ports. Domain modules do not import Svelte, FastAPI, HTTP clients, or provider SDKs. A backend composition root assembles concrete dependencies; modules accept dependencies through their interfaces rather than constructing clients themselves.

Do not create a generic `utils`, `common`, `manager`, or provider registry as a default. Keep helpers near their owner and extract them only when real reuse or variation justifies it. Add an adapter/seam only for actual variation, such as live/fake provider implementations, preview/ZIP renderers, or a proven persistence/deployment need.

## Key interfaces and invariants

### Session and freshness

UI sends domain intents; it does not mutate session objects or `sessionStorage` directly. Session owns stage transitions and freshness dependency rules. Use typed per-artifact status such as `current`, `stale`, `unresolved`, and `not_available`, with a reason where useful. Semantic upstream changes stale dependent artifacts; display-only changes do not. Old results remain available for review but cannot be presented as current.

Each action request carries the local session id, `session_revision`, `action_id`, and required input snapshot. Each result echoes the input revision. Session accepts a result only when its revision matches current state; stale responses must not overwrite newer drafts. Prevent conflicting concurrent UI actions and validate revisions at the backend boundary without storing sessions server-side.

The browser session adapter uses tab-scoped `sessionStorage`. If data is malformed or partly readable while the tab is still open, recovery should be low-friction: restore safe fields, mark unverifiable derived artifacts stale, and offer continue or start fresh. Closing a tab ends the session normally.

### AI adapters and assessment

Use separate concrete role adapters for Responses API and Decisions API. Expose only task-specific operations needed by V1; do not build generic provider routing, registry, or fallback framework. `assessments` accepts candidate collections and hides batching, provider parsing, 0–4 to 1–5 rubric mapping, and effort validation. It returns per-item outcomes so a separable failed item does not discard valid results. AI estimate, user value, active value, and provenance remain distinct; SAW consumes only validated active values.

### Constraints and SAW

`constraints` receives confirmed session-wide hard constraints and candidate facts. It returns `eligible`, `failed`, `needs_review`, or `override`, with reasons and trace. It does not mutate candidates or rank them. SAW receives only eligible candidates with valid active values. No eligible candidates means no SAW calculation; one eligible candidate is not called a winner. Invalid SAW inputs produce structured validation failures, never silent defaults or clamping.

### Retrieval and export

`knowledge_base` hides JSONL loading, keyword matching, and record layout. It returns validated evidence records; invalid cited references produce an unresolved outcome, not a guessed replacement.

`exports` builds one canonical document model from a confirmed session snapshot. Preview rendering and ZIP writing consume the same canonical content through separate concrete adapters. Test the builder, each renderer/writer, and shared-content integration independently.

### Errors

Modules return stable typed/domain errors, such as provider unavailable, timeout, refusal, malformed output, invalid value, invalid evidence reference, invalid active assessment, or stale revision. Routes map these to the JSON error contract; the frontend maps error codes to user-facing actions. Never expose raw exceptions or stack traces. Retry an AI action at most once and preserve the browser draft.

## Testing seams

- Test pure SAW logic with fixed inputs and expected outputs; it has no network, session, or persistence dependency.
- Test knowledge-base retrieval with small curated fixtures, including no match and invalid reference cases.
- Test constraints independently for pass, fail, unknown, override, and all/one eligible cases.
- Test application orchestration with deterministic fake adapters and partial per-candidate failures.
- Test provider HTTP/SDK adapters separately with mocked transport, including timeout, refusal, malformed output, and invalid values. Live API smoke tests are optional, not routine acceptance gates.
- Test session transitions, serialization/recovery, invalidation, and stale-response rejection without UI rendering.
- Test the export document builder, preview renderer, ZIP writer, and an integration case proving both deliver the same canonical content.
- Test routes at JSON request/response boundaries. Frontend feature tests verify intents, error display, and stale states through the session/API-client interfaces.

The main end-to-end design slice is `calculate_ranking`: review action → API route → application orchestration → constraint pre-screen → pure SAW → typed response → session revision/freshness update.

## First implementation order

1. Define the backend domain types and JSON contract for active assessments, constraints, eligibility, ranking results, revisions, freshness, warnings, and structured errors.
2. Implement and test pure `saw` logic.
3. Implement and test `constraints` pre-screen behavior.
4. Implement the `calculate_ranking` application action and thin API route.
5. Implement the frontend session module, `sessionStorage` adapter, API client, and calculation review/results step.
6. Add `knowledge_base` retrieval and candidate proposal flow behind its interface.
7. Add role-specific Responses and Decisions adapters with deterministic fakes and mocked transport tests.
8. Add canonical export document building, preview rendering, and ZIP writing.
9. Add remaining stale-state, recovery, accessibility, and fixed UAS walkthrough checks.

Do not implement later steps by weakening earlier domain invariants. The first vertical slice must remain useful and testable without live AI calls.

## Folder and growth rules

The suggested folders in `ARCHITECTURE.md` are a navigation aid, not required scaffolding. Create folders when code exists. Keep each source file at or below 500 lines; this is a ceiling, not a size target. Split when ownership, change locality, or testability degrades—not mechanically per function.

V1 scalability means changes remain local, interfaces are stable, adapters are testable, actions are stateless, and deployment does not depend on persistent local paths. Add accounts, server persistence, queues, caches, microservices, generic provider systems, shared cross-language packages, or a full design system only after a concrete requirement justifies them.

## Context-loading rule for agents

Load only what the task needs, in this order:

1. `AGENTS.md`
2. `docs/app/DECISIONS.md`
3. The relevant topic contract
4. This document or the relevant module contract
5. Only the source files and tests being changed

Do not preload all report materials, the full historical grilling log, or unrelated modules. The grilling log is historical rationale, not a second specification. If current contracts conflict, stop and resolve precedence with the project owner rather than layering contradictory instructions.
