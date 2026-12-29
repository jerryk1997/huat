# 0008 — Budget overspend carries a negative into next month
**Status:** Accepted · **Date:** 2026-12-29

## Context
Rollover specified underspend only (auto / ask / reset). Overspend was open.

## Decision
An overspent category starts next month with a negative carry: next balance = base − overspend.
Applies to auto-rollover and ask-me budgets. Reset budgets: PROPOSED — still reset to base
(a reset budget means "fixed limit regardless of past"), pending Jerry.

## Consequences
- Overspending has a cost you see, so the pot stays honest.
- Balances can be negative: data model + UI must handle <0 (sign, not colour alone).
- A big overspend can drag a budget negative for several months; may need a "write off"
  action later (PROPOSED, not specced).
- Ask-me prompt needs an overspend variant (carry / cover from another pot / write off) — PROPOSED.

## Alternatives
- Carry nothing (forgive): simpler, but monthly limits become meaningless after a bad month.
