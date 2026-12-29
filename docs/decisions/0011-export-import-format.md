# 0011 — Export/import: `.huat` backup bundle + CSV
**Status:** Accepted (Jerry delegated the choice) · **Date:** 2026-12-29

## Context
Local-first (0003) means no backup unless the user exports. Need a format that restores
everything, is readable by other tools, and survives schema changes.

## Decision
**1. Full backup — `.huat` file (a ZIP):**
```
manifest.json   format_version, app_version, exported_at, counts
data.json       every entity; stable UUIDs; money as integer cents; ISO-8601 dates
documents/      insurance files, named by document UUID (opt-in, see below)
```
- Restore in v1 = replace all data (merge later if needed).
- `format_version` + migrations so old backups import into newer app versions.
- Shared via iOS share sheet (Files/iCloud Drive/AirDrop) — user picks the destination.

**2. Spreadsheet export — CSV:** transactions (date, amount, category, sub-category, note,
source); optionally budgets/goals as separate CSVs. Export only, not a restore path.

**3. Import:** `.huat` restore + bank statement CSV (existing TXN-02).

**Documents (0009):** excluded from backups by default; "include documents" toggle with a
warning that files will leave the phone in the backup. PROPOSED — confirm with Jerry.

**Encryption:** PROPOSED — optional passphrase encryption of `.huat`.

## Consequences
- JSON = full fidelity, human-readable, any language can parse it. ZIP bundles binary files.
- CSV covers "open it in Excel/Sheets".
- The export schema is a public contract: version it, don't break it.

## Alternatives
- Raw SQLite file: easiest, but ties backups to the internal schema; not readable elsewhere.
- JSON only: can't hold documents cleanly (base64 bloat).
- CSV only: loses structure (budgets, rollover, CPF events, links).
