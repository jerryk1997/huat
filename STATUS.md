# Status

**Updated:** 2026-12-29 · **Phase:** design & requirements. No app code.

| Area | State |
|---|---|
| Product scope | Defined; stable enough to build against |
| User stories | 10 epics w/ AC; not estimated or sequenced |
| Visual design | **Tokyo Riso rejected** (2026-12-29, "a bit tacky"); choosing a new direction |
| Design system | **Not written** — only inline CSS in prototypes |
| Architecture | Stack, data strategy, backup format decided; no data model |
| CPF rules | Captured, **unverified**; 2 tables incomplete |
| Docs | Terse working docs + generated handbook (ADR 0007) |
| App code | None |

## Next actions
1. Pick a new visual direction (Riso rejected). Blocks all downstream design.
2. Write `docs/design/design-system.md` from prototypes (tokens, type, spacing, components).
3. Verify `docs/reference/cpf-rules.md` vs cpf.gov.sg; fill age-bracket + allocation tables.
   Drives core calc — wrong is worse than absent.
4. Draft `docs/architecture/data-model.md` (txns, categories, budgets+rollover, goals, CPF,
   insurance).
5. Sequence epics into milestones. CPF calculator first (differentiator, hardest to retrofit).

## Open questions
- Visual direction: Olive & Bone, Tide, or new? What made Riso feel tacky?
- Overspend on **Reset** budgets: still reset to base? (PROPOSED yes; ADR 0008)
- Include insurance documents in `.huat` backups? (PROPOSED opt-in; ADR 0011)
- Passphrase-encrypt backups? (PROPOSED optional; ADR 0011)

## Out of scope
Web + Android in v1 (ADR 0010) · multi-currency (ADR 0010) · direct bank APIs (CSV instead) · investment tracking beyond CPF · multi-user/household ·
non-SG markets.
