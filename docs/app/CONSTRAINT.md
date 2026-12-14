# CONSTRAINT.md

## 1. Technology
- Use Python for backend logic and SAW implementation; use Svelte with Vite and TypeScript for the frontend.
- Use FastAPI as the Python web/API framework.
- UI component and animation libraries have not been selected; add them only when the design needs them.
- See `ARCHITECTURE.md` for the agreed application shape, module boundaries, and request flow.

## 2. SAW Implementation
- SAW calculations must be performed deterministically by the Python backend, never by AI.
- Implement the complete SAW procedure explicitly in backend code.
- Normalize each criterion separately. Different units across criteria are allowed, but all alternatives in one criterion column must use a consistent unit. Normalization does not establish input validity, weight validity, fairness, or ranking correctness.
- Keep normalization, weighting, preference scoring, and ranking logic transparent and traceable.
- AI must not calculate, override, or fabricate SAW results.

## 3. Decision-session and Constraint Rules
- Keep the five SAW criteria fixed in V1. User-specific facts may inform estimates or become explicit session-wide hard constraints, but must not silently change criterion values or weights.
- Hard constraints pre-screen candidates and are not compensatory SAW criteria. Failed candidates remain visible outside the eligible ranking with reasons. Unknown outcomes are `needs_review` and excluded until resolved.
- AI may propose qualitative constraint outcomes, but the user confirms a constraint before it becomes active. Users may override a failed constraint with a reason; show the override and include the candidate in the eligible ranking.
- If no candidates are eligible, do not calculate SAW. If one is eligible, show its eligibility and score without calling it a winner.
- Preserve stale results after upstream edits, but label them stale. Refresh only after an explicit user action. Block SAW on unresolved or invalid values; never silently clamp or use defaults.

## 4. Resource Constraints
- Prioritize free and open-source tools, libraries, and infrastructure.
- OpenAI API credits are limited to $5.50. Minimize unnecessary API calls and token consumption; check current pricing and availability before implementation.
- Keep the Responses API provider configurable where useful, without adding unnecessary abstraction. The Decisions API is a separate OpenAI endpoint, not a Chat Completions-compatible route.

## 5. OpenAI API Roles
- Use the Responses API for brief interpretation, evidence-grounded candidate proposals, natural-language explanations, and a structured numeric Development Effort estimate in person-days.
- Use the Decisions API for rubric-based estimates only for User Impact, Business Value, Validation Value, and Technical Risk. These four 1–5 rubrics are project-specific and provisional.
- Map a Decisions API 0–4 level-index score to 1–5 only for those four rubric criteria using `criterion_value = api_score + 1`; preserve fractional values for SAW and let the user review/edit them. Do not apply this mapping to Development Effort.
- Development Effort is a positive, finite estimate of total work in person-days. Fractional person-days are allowed and must not be rounded before normalization; no maximum is set. It is not calendar duration or team size.
- Treat all provider values, confidence, or probability outputs as AI estimates, not final SAW scores, rankings, or validated facts. Users may review/edit estimates before calculation.
- Keep both API calls in the backend. Do not expose provider credentials in the frontend, repository, or logs.
- Jev and Laya are not dependencies for the current V1 target.
- Neither API may calculate, override, or fabricate the final SAW normalization, weighted preference scores, or ranking; those remain deterministic Python logic.

## 6. Code Quality
- Never write spaghetti code.
- Use clear module boundaries and single-purpose functions.
- Keep business logic separate from API handling and presentation.
- Keep the codebase easy for developers and coding agents to understand: use clear names, a predictable folder structure, and concise, current documentation.
- Keep functions focused and efficient.
- Each source-code file must be no more than 500 lines.
- Avoid unnecessary abstractions, dependencies, and complexity.
- Prefer simple, maintainable, readable implementations that are easy to extend later.
