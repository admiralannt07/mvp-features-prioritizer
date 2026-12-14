# Workspace Instructions

This workspace is for developing the MVP prioritization app and preparing its UAS report materials. It is not the workspace for processing the raw Mendeley sources or generating the synthetic UTS dataset.

## Read First

- `STAGING-OVERVIEW.md` when you need the workspace map
- `PROJECT-SCOPE.md` for workstream boundaries
- `GLOSSARY-MAP.md` and the relevant `GLOSSARY.md` when project terms need clarification
- For general app work: `docs/app/CONTEXT.md` and `docs/app/CONSTRAINT.md`
- For architecture, data flow, session behavior, or module-boundary changes: additionally read `docs/app/ARCHITECTURE.md` and `docs/app/CODEBASE-DESIGN.md`
- For knowledge-base changes: additionally read `docs/app/KB-CONTRACT.md`
- For export changes: additionally read `docs/app/EXPORT-CONTRACT.md`
- For report writing or UAS validation: read `docs/report/REPORT-FRAMING.md`. Use APA-6 as the current project choice; do not block work waiting for a campus template.
- For adding/changing a context-specific glossary or decision record: follow `docs/DOMAIN-MODELING-GUIDE.md`.

Do not load every supporting document for an unrelated task; use only the task-relevant documents. For app tasks, start with `docs/app/DECISIONS.md`, then load only the relevant topic contract and code/test files. Historical grilling logs are rationale, not active specifications; consult them only when needed.

## Agent Task Logging

The hub-and-spoke structure keeps active context concise and reduces context overload/rot through just-in-time retrieval rather than loading a growing transcript.

- At the start of substantive work, read `.temp/agent-task-log/STATE.md`; then open only the logs and source documents relevant to the active task.
- Treat `STATE.md` as one concise current-state snapshot, not an event history. Update it when a task starts, a material decision/status changes, or work is handed off/completed. It should state the active task/status, confirmed context, blockers, next action, and links to relevant logs.
- Write a detailed log for each substantive task or phase in `.temp/agent-task-log/logs/`, using the sequential filename pattern `NNNN-[slug-fase].md` (for example, `0001-report-outline.md`). Number globally within `logs/`; do not renumber existing logs.
- Each log records the task goal/scope, verified facts and their source paths, decisions, files changed, checks actually run and their results, unresolved issues, and next steps. Distinguish facts from assumptions.
- Keep state and logs lean: link to source documents instead of copying them; do not store full conversation/tool transcripts, irrelevant output, credentials, or private user data. Do not log every tool call.
- Treat completed logs as historical. Record later changes in a new sequential log rather than silently rewriting the earlier task history.

## Architectural Decision Records

- Record an ADR only when all three conditions apply: the decision is hard to reverse, surprising without context, and the result of a real trade-off between alternatives.
- Store workspace-wide or cross-context ADRs in `docs/adr/`; store a qualifying context-specific ADR in that context's `adr/` directory (for example, `docs/report/adr/`). Use `NNNN-short-slug.md`, incrementing from the highest number in that ADR directory. The normal entry is a short title plus 1–3 sentences covering context, decision, and reason. Add `Considered Options` or `Consequences` only when they provide useful context.
- ADRs preserve why a qualifying architectural decision was made; current code/contracts define what the system does. Task logs record work and progress and do not replace ADRs.
- When an architectural decision changes, write a new ADR that links the previous decision. Do not overwrite or delete the earlier record unless version-control history is verified to preserve it.

## Context-Specific Glossaries and Decisions

- Follow `docs/DOMAIN-MODELING-GUIDE.md` when adding a domain/context or recording its vocabulary and decisions.
- `GLOSSARY-MAP.md` maps distinct contexts; the root `GLOSSARY.md` contains terms shared across the app, knowledge-base, and UTS workstreams. Keep genuinely report-specific terms in `docs/report/GLOSSARY.md`.
- Use a context-root `DECISIONS.md` for discoverable decisions that do not meet the formal ADR threshold. Formal ADRs remain selective and must meet all three criteria in the guide.
- Workspace-wide ADRs belong in `docs/adr/`; qualifying report-context ADRs belong in `docs/report/adr/`. The report ADR directory is intentionally reserved and currently empty.

## Workstream Boundaries

- The app uses the prepared static artifact at `data/knowledge-base/knowledge-base.jsonl`. Do not process raw source CSVs or run the curation pipeline from this workspace.
- `data/uts-saw-reference/` contains a hypothetical catfish-farming UTS case for SAW calculation checking only. Do not mix it into the knowledge base or use it as an end-to-end app acceptance scenario.
- Source CSVs and generation scripts remain in the original dataset workspace. Treat files copied here as reference inputs; preserve them unless the user explicitly asks to update a copy.
- The app's agent-oriented ZIP export is a generated user deliverable. It is not this workspace's `AGENTS.md` and must not replace target-repository instructions.

## App Rules

- `docs/app/CONTEXT.md` and `docs/app/CONSTRAINT.md` are the authoritative app requirements for this workspace. The former app-dev workspace is historical and is not an active source of truth here.
- Follow `docs/app/CONTEXT.md`, `docs/app/CONSTRAINT.md`, and the topic contracts in `docs/app/` while working in this workspace. Do not search for or update the former app-dev workspace unless the user explicitly requests historical comparison.
- SAW arithmetic must be deterministic Python logic. An AI model must not calculate or override SAW scores or rankings.
- Keep app modules separate and focused; keep every source-code file at or below 500 lines.
- Keep source evidence, AI estimates, user edits, and synthetic assumptions distinct. Never invent source references or claim estimates are measured facts.
- The knowledge base may ground suggestions only where relevant source records exist. Do not create unsupported feature suggestions when evidence is absent.

## Report Claims

- Use APA-6 and the agreed five-chapter outline; do not wait for a campus template.
- The UAS work does not include testing with real users.
- Do not claim proven time/cost savings, improved business outcomes, or universally optimal/robust feature rankings.
- Treat SAW weights and the four 1–5 rubric settings as provisional, not objectively established values. Development Effort is a positive estimate in person-days, not a 1–5 rating.
- Responses API/Decisions API outputs are model estimates; do not claim integration is implemented until verified. Python SAW alone calculates the final scores and ranking.
- The project uses SAW only; Excel comparison checks arithmetic consistency on matching inputs, not sensitivity, rank reversal, or cross-method robustness.
- Report only checks and results that were actually completed.
