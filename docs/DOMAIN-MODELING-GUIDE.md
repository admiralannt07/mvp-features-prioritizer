# Context-Specific Glossaries and Decision Records

Use this guide when adding a domain/context or changing terms and decisions that cross app, data, report, or other workspace boundaries. First inspect `GLOSSARY-MAP.md`, the relevant glossary, and the applicable workspace instructions; do not create a new context merely because files are in a different folder.

## Map contexts and terms

1. **Confirm the boundary.** Identify what the context owns, what it consumes from other contexts, and what it must keep separate. Resolve conflicting or overloaded terms with the project owner rather than silently choosing a meaning.
2. **Keep shared terms shared.** The root `GLOSSARY.md` holds vocabulary shared across workspace contexts. Put only genuinely context-specific terms in a context-local `GLOSSARY.md`, close to the documents that own that language.
3. **Update the map.** When a distinct context is added, update root `GLOSSARY-MAP.md` with a link, a short description, and the relationships to existing contexts. Do not duplicate complete definitions in the map.
4. **Keep glossary entries semantic.** Define what a term means in one or two sentences; identify disfavored synonyms under `_Avoid_`; bold glossary terms referenced in another definition. Glossaries define language, not implementation details, requirements, or decision rationale.
5. **Preserve consistency.** Cross-link canonical shared terms instead of redefining them locally. Check that the map, local glossary, report/contracts, and observed behavior do not contradict one another.

## Record decisions at the right scope

- Use a context-root `DECISIONS.md` for accepted, context-specific conventions whose rationale should remain discoverable but that do not qualify as formal ADRs. Keep entries concise, state the decision and why, and link to the current source of truth. When a decision changes, mark the old entry as superseded rather than silently erasing its history.
- Use a formal ADR only when **all three** conditions hold: the decision is hard to reverse, surprising without context, and the result of a real trade-off.
- Put workspace-wide or cross-context ADRs in `docs/adr/`. Put a qualifying context-specific ADR in that context's `adr/` directory; for the report context this is `docs/report/adr/`.
- Number ADRs as `NNNN-short-slug.md`, incrementing from the highest number in the same ADR directory. Do not treat a context-local ADR number as globally unique.
- Do not create unused ADR directories by default. `docs/report/adr/` is an intentional exception reserved for future qualifying report-context ADRs; it remains empty until one is needed.

## Adding a new context

1. Read the current map, shared glossary, relevant local instructions, and source-of-truth documents.
2. Write down the proposed boundary and relationships before adding files; ask for clarification if two contexts assign different meanings to the same term.
3. Add or update the local glossary and context `DECISIONS.md` only when there is actual content to record.
4. Update `GLOSSARY-MAP.md` and the relevant `AGENTS.md` guidance so later agents can find the context's sources of truth.
5. Verify relative links and ensure no local term contradicts or duplicates a shared definition without an explicit reason.
