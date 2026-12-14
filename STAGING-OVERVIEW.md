# MVP Prioritization App + UAS Workspace

This is a staging workspace for the app prototype and UAS report materials. It is not the source-data curation workspace.

## Layout

- `docs/app/` — authoritative app requirements and contracts for this workspace: product behavior, constraints, architecture, knowledge-base use, export behavior, and design decisions.
- `docs/report/` — UAS report framing. Add the campus template here when it is copied into this workspace.
- `data/knowledge-base/` — prepared static knowledge base plus curation evidence for reference.
- `data/uts-saw-reference/` — the separate hypothetical UTS case and SAW calculation outputs.
- `assets/` — optional report artwork.
- `GLOSSARY.md` — shared project terms.
- `PROJECT-SCOPE.md` — scope and boundaries for this workspace.
- `AGENTS.md` — instructions specific to this workspace.

## Important boundaries

The app reads `data/knowledge-base/knowledge-base.jsonl`; it does not process the raw Mendeley CSV files. The UTS catfish case is only a separate SAW calculation reference, not knowledge-base content or an end-to-end app test. The original source files, curation scripts, and UTS-generation script remain in the original dataset workspace.

The campus UAS template is not present in the current workspace yet. The DOCX found under `dataset/uts/laporan/` is `3-draft-uts-setengah-tahap.docx`, an UTS draft rather than the campus UAS template.
