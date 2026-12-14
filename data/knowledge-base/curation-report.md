# Knowledge Base Curation Report

## Result

- Canonical output: `knowledge/1-knowledge-base.jsonl`
- Primary source: `After Processing.csv`
- Verification source: `After Preprocessing.csv`
- Retained knowledge-base records: 8796
- Validation: PASS

## Curation

- Primary input rows: 8854
- Malformed rows removed: 0
- Rows missing `Requirement ID` removed: 0
- Rows missing requirement text removed: 0
- Overlong rows removed: 0
- Duplicate requirement groups merged: 58
- Verification rows: 8854
- Primary rows without a verification match: 1
- Verification matches use the composite key `(Project ID, normalized original requirement text)` because the two processed files have largely different Requirement ID values.

## Schema Decisions

- One requirement is one retrieval unit. No fixed-size chunking is applied.
- The source has no `Dat_ID`; `dat_id` is `null` in `source_refs`.
- The source has no explicit `domain` or `target_user` fields. `domain` preserves `Project Name` as the closest source product-context label; `target_user` is `null`.
- `requirement_type` preserves the source `Class` value without mapping it to a new taxonomy.
- `related_issues` preserves source `Problem Type` and `Problem Description` values.
- `related_suggestions` preserves source `Improvement Suggestion` values.
- `keywords` are generated deterministically from requirement text, project context, and source class.
- `origin` is `evidence-derived` for every record. No runtime feature or criterion estimate is included.

## Outputs

- `knowledge/1-knowledge-base.jsonl`: canonical static knowledge base.
- `outputs/1-curation-log.json`: counts, validation, traceability, and known source limitations.
- `outputs/2-domain-distribution.csv`: D1-D5 dataset distribution and project-context distribution.

No source file was modified. The knowledge base does not claim production validation or universal feature priorities.
