# 0010 — v1 scope: iOS only, SGD only
**Status:** Accepted · **Date:** 2026-12-29 · Supersedes the web timing in 0002

## Context
0002 had web "shortly after" iOS, with no date. Multi-currency was open.

## Decision
- **Web is not a priority.** v1 = iOS only; web and Android have no timeline.
- **SGD only in v1.** No currency field on amounts.

## Consequences
- All design effort goes to the phone; no responsive/desktop pass needed for v1.
- Expo (0001) still keeps web/Android possible later.
- SGD-only simplifies money formatting and maths. Overseas card spend imports as the SGD
  amount on the statement.
- Adding currencies later = schema migration (currency per amount, FX rates). Keep money in a
  single type so the change is local.

## Alternatives
- Multi-currency from day one: real for travellers, but cost everywhere for a v1 edge case.
