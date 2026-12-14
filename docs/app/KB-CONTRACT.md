# Knowledge-Base Runtime Contract

This is the app-facing contract for the prepared static knowledge base. The detailed source-corpus curation procedure stays in the original dataset workspace and is intentionally not copied here.

## Artifact

- Runtime input: `data/knowledge-base/knowledge-base.jsonl`.
- The app reads this prepared artifact; it does not ingest or transform raw CSV sources.
- The knowledge base contains source-grounded software requirements across domains where valid source records exist.
- The separate UTS catfish case is not knowledge-base content.

## Record Meaning and Fields

Each record represents one curated source-grounded requirement. It is evidence for feature proposals, not a feature catalog or proof of production success.

Conceptual fields:

- `kb_id`: stable identifier assigned to a curated record; not a source identifier.
- `requirement_text`: source requirement text in English.
- `domain`: source domain or product-context label, when available.
- `target_user`: source target-user value, or `null` when unavailable.
- `requirement_type`: source requirement type.
- `related_issues`: source issue values.
- `related_suggestions`: source suggestion values.
- `keywords`: deterministic retrieval metadata.
- `source_refs`: traceable source references (`req_id`, `p_id`, `dat_id`, `source_file`); unavailable source IDs remain `null` rather than being invented.
- `origin`: `evidence-derived` for every static record.

Runtime context, proposed features, criterion estimates, rationale, assumptions, user edits, and SAW results belong to a user's decision session, not to these static records.

## Runtime Use

The cross-cutting decision rules live in `DECISIONS.md`; this contract owns knowledge-base retrieval and evidence status.

- Search with deterministic keyword matching and metadata filters; retrieve relevant records rather than loading the full corpus into a prompt.
- The current design retrieves 8–12 relevant records when available.
- User-facing proposals and explanations follow the language of the user's brief; stored requirement text remains English.
- Responses API may use the confirmed context and retrieved records to propose feature candidates, rationale, assumptions, and source traces. Verify every referenced record exists before returning a proposal.
- Decisions API may estimate User Impact, Business Value, Validation Value, and Technical Risk using their provisional 1–5 rubrics. Its score/confidence/probabilities are model estimates, not source evidence or a final SAW score. Map its 0–4 score to 1–5 only for these four rubric criteria; keep estimates distinct from user edits and retain evidence traces separately.
- Responses API may propose Development Effort as a structured numeric estimate in person-days, based on the confirmed context and relevant evidence where available. It is an AI estimate, not source evidence; require a finite positive value, allow fractions, and do not map it to the rubric scale.
- The user can review and change candidate values and effort estimates before calculation. The deterministic Python engine alone performs SAW normalization, weighting, scoring, and ranking.
- If no relevant evidence is found, the app may ask within the two-clarification-question total session limit. Count only user-visible clarification questions; technical retries and internal validation do not count. If evidence still does not match, explain the limitation and let the user revise the brief or stop. Do not create unsupported AI suggestions.
- User-added candidates are allowed. Run the same deterministic retrieval when relevant; if no records match, retain the candidate as user-provided with `no_relevant_evidence`. Never invent a source reference.
- Validate every cited `kb_id` against the loaded artifact. An invalid or missing record makes the proposal unresolved; do not silently drop or replace the reference.
- Keep source evidence, AI rationale/estimates, user-provided details, and assumptions distinct. The main UI uses plain-language evidence labels and optional detail; technical identifiers remain available for audit.
