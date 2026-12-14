# Agent-Oriented Export Contract

This document is the source of truth for the app's agent-oriented export package. The package is a draft handoff for the user to review; it does not connect to coding agents or modify a target repository. Cross-cutting decision status and freshness rules are indexed in `DECISIONS.md`.

## Delivery and Review

- Deliver one ZIP file.
- Let the user preview the documents in the app before downloading.
- The user may return to edit the confirmed context or feature selection.
- Preview and ZIP must use the same document-content generator.
- If context, constraints, candidate semantics, assessments, ranking, or selection changes after preview, mark the preview/package stale. Require refresh before download; show stale status and affected content clearly.
- Download does not clear, lock, or alter the browser session.
- A full in-app editor for rewriting each generated document is not required for V1.

## Package Contents

Every ZIP contains:

- `PRD.md`
- `FEATURE-PRIORITIES.md`
- A generic, project-tailored `AGENTS.md`
- One high-level ticket per feature selected by the user; this list may be empty

Include the complete and relevant context needed for the agentic handoff without copying the full knowledge base or raw provider prompts/responses. Preserve provenance/status distinctions among source evidence, AI estimates, user edits, constraints, overrides, and assumptions. Include freshness/stale status wherever relevant.

### `PRD.md`

Keep it concise and reviewable. Include product context, problem, target users, goal, feature scope, assumptions, and unknowns. Include technical details only when the user has supplied or confirmed them. Generated prose follows the language of the user's brief.

### `FEATURE-PRIORITIES.md`

- Include eligible candidates and their rank, SAW score, short rationale, and whether the user selected them for a ticket. Keep excluded candidates in a separate section with constraint failure/`needs_review` reasons; show user overrides and reasons.
- Include clear evidence-status, assumption, AI-estimate, user-edit, and freshness labels. Do not present the ranking as an optimized complete MVP bundle.
- If one candidate is eligible, report that no eligible comparison exists; do not call it a winner. If no candidates are eligible, state that no SAW ranking was produced.

### Generic `AGENTS.md`

Use only confirmed project context. Tell coding agents to read the package, respect the agreed scope, and ask when information is missing. Do not assume the target repository's structure, stack, or test commands. Do not replace or override an existing target-repository `AGENTS.md`.

### Feature Tickets

Create exactly one high-level ticket for each selected feature. Each ticket contains:

- Feature name and priority
- User need
- Expected outcome
- Acceptance criteria
- Relevant sources or assumptions

Add technical details only when they are known. If no features are selected, the ZIP still downloads with no tickets.

## Feature Selection and Dependencies

- Show ranked candidates with no features selected by default.
- A soft hint may suggest starting with 3–5 selected features; it is guidance, not a limit.
- Users may select any number of candidates, including none.
- If a selected feature depends on an unselected feature, show the dependency and let the user decide whether to add it. Never select dependencies automatically.
