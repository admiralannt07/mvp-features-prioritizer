# App Context

This is the concise product and behavior overview for the MVP prioritization app. The agreed design baseline and cross-cutting decisions are indexed in [`DECISIONS.md`](DECISIONS.md). Load related contracts only when the task needs their detail:

- Technical stack and code constraints: `CONSTRAINT.md`
- Application architecture and data flow: `ARCHITECTURE.md`
- Knowledge-base data and retrieval boundary: `KB-CONTRACT.md`
- Agent-oriented ZIP package: `EXPORT-CONTRACT.md`
- UAS validation plan and report claims: `../report/REPORT-FRAMING.md`

## Purpose and Users

The app helps founders and small product teams rank candidate features for an MVP. It is designed for varied product contexts, but suggestions depend on relevant evidence in the prepared knowledge base. It ranks individual features; it does not choose an optimal feature bundle.

MVP feature choices may rely on intuition or perceived urgency and can contribute to scope growth or delayed validation. These effects are not measured by this project. The app provides decision support, not business truth or a guarantee of success.

## Main Flow

1. The user describes the product, target users, problem, and MVP goal in free text.
2. The Responses API helps extract a structured context and, when needed, ask no more than two clarification questions total per session.
3. After explicit privacy consent before the first AI call, the user reviews and confirms an editable context summary before feature proposals. The user may answer at most two clarification questions total; retries and internal validation do not count. Any unresolved information remains unresolved.
4. The backend retrieves relevant source requirements using deterministic keyword matching and metadata filters; it does not send the full knowledge base to a model.
5. The Responses API proposes evidence-grounded feature candidates, rationale, assumptions, and source traces.
6. The Decisions API estimates four rubric-based values—User Impact, Business Value, Validation Value, and Technical Risk—on the provisional 1–5 scale. Its score/confidence/probabilities are estimates, not a SAW score or ranking.
7. The Responses API proposes Development Effort as a structured numeric estimate in person-days. It is a positive estimate of total work, may be fractional, and is not capped at 5; it does not mean calendar duration or team size.
8. The user reviews and may edit candidates, rubric values, effort estimates, and confirmed constraints. AI estimates, user edits, active values, source evidence, and assumptions remain distinct.
9. The deterministic Python SAW engine normalizes each criterion, applies the project weights, and computes final scores and ranking; AI does not calculate or override them.
10. The user reviews results and may prepare an agent-oriented export. Its detailed behavior is in `EXPORT-CONTRACT.md`.

If relevant evidence is still unavailable within the clarification limit, explain the limitation and let the user revise the brief or stop. Do not make unsupported feature suggestions. User-added candidates remain allowed and labeled user-provided; attempt deterministic evidence retrieval, but do not fabricate source references.

## V1 Product Baseline

- Use one free-text input with a few examples and an optional brief outline; the outline is never required.
- Show the user an editable context summary and wait for Continue before proposing features.
- Propose six feature candidates by default. Allow 1–12 candidates in a session; the user may add, edit, or remove candidates.
- Use five fixed, read-only SAW criteria: User Impact (25%, benefit, 1–5 rubric), Business Value (25%, benefit, 1–5 rubric), Validation Value (20%, benefit, 1–5 rubric), Development Effort (15%, cost, positive estimate in person-days), and Technical Risk (15%, cost, 1–5 rubric). User-specific information does not add or silently alter criteria.
- The four rubric criteria use provisional 1–5 ratings. Development Effort is an estimate of total work in person-days; fractional values are allowed, must be positive, and are not capped at 5. A person-day is not calendar duration or team size. The user can review and edit all proposed values.
- The Decisions API 0–4 level-index mapping to `criterion_value = api_score + 1` applies only to the four rubric criteria; it does not apply to Development Effort. Responses API structured output proposes the numeric effort estimate.
- SAW normalizes each criterion separately, so different units across criteria are permitted when values within each criterion column use a consistent unit. Normalization does not validate the inputs or weights and does not, by itself, guarantee fairness or a correct ranking.
- The weights are provisional project settings. Their rationale is conceptual, not an objectively established standard; see the UAS report plan for evidence and claim limits.
- Keep the interface in simple English; accept Indonesian briefs and respond in the user's language. If output is mixed or ambiguous, show it with edit/regenerate options; do not auto-translate source evidence.
- Use plain-language evidence status: supported, partially supported, no relevant source found, or user-provided. Show AI estimates and assumptions as separate labels. Put detailed evidence traces behind optional progressive disclosure; keep technical IDs available for audit but out of the primary UI.
- Provide a web result and CSV calculation export plus the agent-oriented ZIP defined in `EXPORT-CONTRACT.md`. No account, saved history, cross-tab synchronization, or PDF export in V1. Session state is tab-scoped and cleared when the tab closes.


## Trust and Scope Guardrails

- Keep source evidence, Responses API proposals, Decisions API criterion estimates, user edits, and synthetic UTS assumptions distinct.
- Every evidence-based proposal should have a trace to relevant knowledge-base records where available.
- The UTS catfish case is only a separate SAW calculation reference. It is not knowledge-base content or an end-to-end app test.
- UAS checks use fixed scenarios and compare Python SAW with manual Excel using identical inputs. They do not include real-user testing.
- Do not claim proven time or cost savings, improved business outcomes, universally optimal priorities, or industry-wide validation.
