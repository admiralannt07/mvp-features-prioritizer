# Application Architecture

**Status:** Agreed V1 design baseline (2026-12-14). Local development is the current target; deployment portability is a design constraint, not a V1 deployment feature. See [`DECISIONS.md`](DECISIONS.md) for cross-cutting decisions and topic contracts.

Use this document for application structure and runtime boundaries. Module ownership, interfaces, dependency direction, and test seams are defined in [`CODEBASE-DESIGN.md`](CODEBASE-DESIGN.md). Product behavior, data contracts, and UAS evidence remain defined in their own documents below.

## Source of truth

- `CODEBASE-DESIGN.md` — module ownership, interfaces, dependency direction, and test seams
- `CONTEXT.md` — product behavior and user flow
- `CONSTRAINT.md` — selected stack and code-quality rules
- `KB-CONTRACT.md` — knowledge-base fields and retrieval behavior
- `EXPORT-CONTRACT.md` — generated documents, preview, and ZIP rules
- `../report/REPORT-FRAMING.md` — UAS scope and validation scenarios

Avoid copying those detailed requirements here; this document describes how the parts fit together.

## V1 shape

- Keep one repository in the destination workspace, with separate frontend, backend, data, and documentation folders.
- Build one Svelte/Vite/TypeScript frontend and one FastAPI/Python backend. This is a modular app, not a set of separately deployed services.
- For V1, run the frontend and backend separately for local development. Keep the frontend behind a base-URL-configured JSON API client; keep backend actions stateless, environment-configured, and independent of persistent writable local paths.
- Package the prepared knowledge-base artifact as static runtime data. Generate exports transiently.
- V1 has no account system, database, server-side session history, cross-tab synchronization, or usage analytics. Browser `sessionStorage` is the decision-session source of truth; closing a tab ends that session.
- Public deployment is deferred. Before publication, add access/abuse controls, request limits, provider spending limits, secret management, privacy review, and hosting-appropriate rate-limit state.

## Suggested code layout

Create folders as their code is needed; this is a map, not a requirement to scaffold empty folders.

```text
frontend/src/
  steps/
    brief/
    candidates/
    results/
    export/
  lib/
    api/
    session/

backend/app/
  api/
  schemas/
  ai/
  knowledge_base/
  saw/
  constraints/
  exports/

data/knowledge-base/knowledge-base.jsonl
docs/app/
docs/report/
```

Keep API routes focused on request/response handling. Put AI orchestration, retrieval, SAW, and export work in their respective modules. Do not add generic layers or separate services without a concrete need.

## Request and data flow

1. The browser sends the user's brief to the context action after explicit privacy consent. The backend uses the Responses API to return a clarification prompt or draft context summary. Count only clarification questions shown to the user; technical retries and internal validation do not count. The user may answer at most two, then reviews and confirms the summary. If information remains insufficient, leave it unresolved; let the user revise or stop.
2. After confirmation, the backend retrieves relevant records according to `KB-CONTRACT.md` and sends only those records with the confirmed context to the Responses API. It validates candidate proposals and source references before returning them. Never create unsupported AI proposals or fabricate references. User-added candidates are allowed and remain labeled user-provided; retrieve evidence deterministically when relevant records exist.
3. The backend sends each candidate, relevant evidence, and the four ordinal criterion rubrics to the Decisions API. Returned score/confidence/probabilities are model estimates; map the API's 0–4 score to 1–5 with `criterion_value = api_score + 1` only for User Impact, Business Value, Validation Value, and Technical Risk. These outputs are not SAW scores. User-added candidates without relevant knowledge-base records may still receive estimates from confirmed context and user-provided facts; label them as estimates, not source-backed values.
4. The Responses API also proposes Development Effort as a structured numeric estimate in person-days. Validate it as finite and positive; allow fractional values and do not map it to a 1–5 scale or round it before SAW.
5. User-provided facts may become explicit session-wide constraints or be used as context for labeled estimates; do not silently fold them into the five fixed criteria. AI may propose qualitative constraint outcomes, but the user confirms constraints before activation. Hard constraints pre-screen candidates; they are not SAW criteria. Failed candidates stay visible outside the eligible ranking with reasons. Unknown outcomes are `needs_review` and excluded until resolved. A user may override a failed constraint with a reason; mark the candidate `override` and include it in the eligible ranking. If no candidates are eligible, do not run SAW. With one eligible candidate, show eligibility and its SAW value without calling it a winner.
6. The user reviews and edits candidates, constraint outcomes, rubric values, and effort estimates in the browser. Store AI estimates, user values, active values, and provenance separately; SAW reads only active values. Block calculation on unresolved/invalid values and identify fields. The deterministic Python module alone returns normalized criterion values, final scores, and ranking.
7. For export, the backend builds the document content used for both preview and ZIP download. It uses the current session context, constraints, feature selections, decision values, ranking, evidence status, assumptions, overrides, and freshness. Include complete and relevant context for the agentic handoff, but no full knowledge base or raw provider prompts/responses. Keep generation transient; do not store the package or decision history server-side.

Use small stage-specific JSON actions for context, candidate proposals, assessments, SAW, preview, and ZIP generation. Keep the frontend dependent on an API client and JSON contracts. Validate request/response shapes at the backend boundary. Include a local session id, session revision, and action id with the required input snapshot; return revision/result metadata so stale responses can be rejected without backend session storage.

## Session and privacy

- Keep the current decision session in browser `sessionStorage`. It survives refresh in the same tab, is independent across tabs, and is cleared when the tab closes. Provide an explicit clear-session action. Do not persist credentials or secrets there.
- If session data is malformed or partially readable while the tab is still open, use a simple recovery view: restore readable fields, mark unverifiable derived results stale, and offer continue or start fresh. Do not confuse this with tab closure, which ends the session normally.
- Send only the session data needed for the current API action. The backend does not retain session state between requests and does not write user sessions to a database.
- Keep provider credentials in backend environment configuration. Never put them in frontend code, browser storage, repository files, or logs.
- Require explicit privacy consent before the first AI call and advise users not to enter confidential or personal information. Do not claim automatic anonymization.
- Log technical metadata only (action type, request id, duration, status, error category, provider availability). Do not log briefs, prompts/responses, source content, criterion/session values, or secrets. Do not add analytics in V1.

## AI and failure boundaries

- Responses and Decisions API calls happen through the backend only. Treat model output as untrusted input: validate its structure and values, and confirm every cited knowledge-base record exists before returning proposals.
- Treat provider unavailable, timeout, refusal, malformed output, invalid value, and invalid source reference as distinct structured errors. Retry an AI action automatically at most once; preserve the browser draft and show retry/edit/stop. Do not substitute defaults or invent a value. Frontend prevents conflicting concurrent actions; backend validates revisions/state.
- Semantic edits to confirmed context, constraints, candidate meaning, evidence, assumptions, assessments, or feature selection mark dependent downstream artifacts stale. Preserve old results for review, but refresh only on explicit user action. Display-only edits do not invalidate calculations.
- Do not silently substitute one API's output for the other's intended role. A technical retry does not count as a user clarification question. Follow the evidence and clarification limits in `CONTEXT.md` and `KB-CONTRACT.md`.

## Export boundary

The backend generates the preview and ZIP from the same document content so they do not drift. Keep generation transient; do not store exports or decision history on the server. Follow `EXPORT-CONTRACT.md` for the package contents and selection rules.

## Test baseline

- Unit-test deterministic Python logic, especially SAW, criterion-value mapping, and keyword retrieval.
- Test Responses/Decisions API adapters with predictable test doubles, including malformed/refusal responses; do not require live API calls for routine tests.
- Run the fixed UAS functional scenarios manually, including review/edit of criterion estimates, Python-versus-Excel SAW comparison, and export preview/download. Also test retrieval/reference validation, provider failure paths with doubles, stale-state behavior, constraint pre-screen/override, shared preview/ZIP generation, and a manual accessibility walkthrough. The exact UAS scenarios and claim limits are in `../report/REPORT-FRAMING.md`.
- V1 does not include real-user testing or a full browser-automation setup.

## Deployment gate

V1 is local-first and has no public URL by default. Before any public deployment, revisit access protection, request limits, provider spending limits, and how rate-limit state works in the chosen hosting environment. A hosting provider's free request quota does not cap charges from the external AI provider. Do not deploy a publicly callable AI endpoint without those protections.
