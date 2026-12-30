# 2026-12-29 — Scope decisions; Tokyo Riso review starts

## Worked on
- Jerry answered the open questions:
  - Overspend → carry negative ([0008](../decisions/0008-overspend-carries-negative.md)).
  - Insurance docs in app storage, file never leaves phone ([0009](../decisions/0009-insurance-docs-stay-on-device.md)).
    Read as: AI gets on-device-extracted text only.
  - Web not a priority; SGD only in v1 ([0010](../decisions/0010-v1-ios-only-sgd-only.md)).
  - Export/import format delegated to Claude → `.huat` ZIP + CSV ([0011](../decisions/0011-export-import-format.md)).
  - Huat is final → "Finlet" ×2 in `prototypes/index.html` replaced.
- Folded into overview, user-stories (BUD-02, INS-02, SET-02, new SET-06), data-model, stack.
- Started Tokyo Riso review: rendered v3 for Jerry, wrote review points (below).

## Tokyo Riso v3 — what's there
Screens: home (light+dark), transactions (light+dark), insurance (dark). Not covered: budgets,
goals, CPF, insights, onboarding, settings.
Language: warm paper `#ece6d2`/`#f5f1e0` on ink `#2b2825`/`#211e1a`; spot inks coral `#ff5c4d`,
yellow `#ffd84d`, teal `#4dd9c8`, lilac `#b8a4ff`; 1.5px ink borders; hard offset shadows
2–3px; radius 7–12px, pills 100px; system font (SF Pro) only.

## Review points (for Jerry)
1. Coral is both brand accent and "over budget" → the hero remaining figure and goal card read as
   alarms. Split accent from negative.
2. Money in = yellow, out = teal: teal reads as positive. Needs sign + label, not colour alone.
3. System font only — riso character comes from colour/borders; consider a display face for figures.
4. Small grey meta text (`#a89b85` on dark) likely fails contrast.
5. Only 3 of ~8 screen types exist; CPF screen (the differentiator) is unexplored in this style.

## Outcome
Jerry re-viewed the renders: Riso feels "a bit tacky" → **rejected**. Next: compare Olive &
Bone and Tide (round 2) or start a new direction.

## Decided
0008–0011 above.

## Open
In STATUS.

## Next
Choose a new direction → then extract design system.
