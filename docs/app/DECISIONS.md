# App Design Decisions

**Status:** Agreed V1 baseline, 2026-12-14. This is a compact index, not a transcript or replacement for the contracts.

## Read by task

- Product behavior and user flow: [`CONTEXT.md`](CONTEXT.md)
- Runtime, session, JSON actions, privacy, deployment, failure behavior: [`ARCHITECTURE.md`](ARCHITECTURE.md)
- Module ownership, interfaces, seams, dependency direction, test surfaces: [`CODEBASE-DESIGN.md`](CODEBASE-DESIGN.md)
- SAW, fixed criteria, constraint and calculation rules: [`CONSTRAINT.md`](CONSTRAINT.md)
- Evidence retrieval and source-reference behavior: [`KB-CONTRACT.md`](KB-CONTRACT.md)
- Agentic export contents and freshness: [`EXPORT-CONTRACT.md`](EXPORT-CONTRACT.md)

Read only the contract relevant to the task. Do not load the full grilling log unless investigating why a decision was made.

## Decision summary

- Build local-first V1 for one user, with separate Svelte/Vite/TypeScript frontend and FastAPI/Python backend. Preserve stateless JSON/API seams for future web deployment; public deployment, accounts, server-side sessions, and cloud infrastructure are out of scope for V1.
- Keep the five SAW criteria fixed. User-specific facts may inform labeled estimates or become explicit, session-wide hard constraints; never silently change criteria, weights, or scores.
- Hard constraints pre-screen candidates. Failed candidates remain visible outside the eligible ranking. Unknown status is `needs_review`. User-confirmed overrides require a reason and remain visible in ranking and export. No eligible candidates means no SAW calculation; one eligible candidate is not called a winner.
- The user confirms context and proposed constraints. Ask at most two user-visible clarification questions per session. Unresolved information stays unresolved; unsupported AI feature proposals and fabricated source references are forbidden.
- Allow user-added candidates and deterministic retrieval. Store source evidence, AI estimates, user values, active values, and assumptions distinctly. SAW reads only validated active values.
- Browser `sessionStorage` is session source of truth, isolated per tab and cleared on tab close. The backend is stateless and logs technical metadata only. Require privacy consent before the first AI call; never claim automatic anonymization.
- Upstream semantic changes mark downstream artifacts stale. Preserve drafts and old results; refresh only on explicit user action. Provider actions retry at most once and preserve user work on failure.
- Evidence UX uses plain-language status labels and progressive disclosure. Agentic ZIP includes complete, relevant handoff context without the full knowledge base or raw provider prompts/responses. Preview and ZIP share one generator; stale previews must refresh before download.
- Public release requires access/abuse protection, rate limits, provider spending limits, secret management, privacy review, and a hosting-appropriate rate-limit strategy.
- Codebase design favors deep domain modules, small role-specific interfaces, one-way dependencies, explicit composition, and test seams. Avoid speculative abstractions and distributed infrastructure; see `CODEBASE-DESIGN.md`.

## Source precedence and conflict handling

1. This file indexes decisions; it does not override a detailed contract.
2. The topic contract linked above is authoritative for its subject. `CONTEXT.md` defines product behavior; `CONSTRAINT.md` defines fixed SAW and validation rules; `ARCHITECTURE.md` defines runtime/data flow; `KB-CONTRACT.md` defines evidence; `EXPORT-CONTRACT.md` defines package behavior.
3. `../report/REPORT-FRAMING.md` governs UAS scope and claims, not implementation behavior.
4. If two current contracts conflict, do not choose silently. Mark the conflict, ask the project owner, then update both relevant documents and this summary if the decision changes.
5. `../.temp/agent-task-log/logs/0009-app-design-grilling.md` is historical rationale for the Q1–Q78 interview. Use only when a rationale or exact answer is needed; it is not the current specification.

## Documentation status

`docs/app/` is the authoritative app-design source for this workspace. The former app-dev workspace is historical and is not an active source of truth. Do not create synchronization work or load former-workspace documents unless the user explicitly requests historical comparison. No implementation is claimed by these design documents.
