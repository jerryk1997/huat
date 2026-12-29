# 0009 — Insurance documents never leave the phone
**Status:** Accepted · **Date:** 2026-12-29

## Context
Users upload policy PDFs/images. AI parsing (BYOK, 0004) needs the content; documents are
highly sensitive.

## Decision
- Files are stored in app-private storage on the device (filesystem; DB holds a pointer).
- The file itself is never sent anywhere — not to AI providers, not to any server.
- For AI parsing, text is extracted **on device** (PDF text layer / on-device OCR) and only
  that text goes to the user's AI provider.

## Consequences
- Consistent with 0003; strongest privacy story for the most sensitive data.
- Needs on-device text extraction + OCR (iOS Vision is available; check Expo support).
- Scanned/poor-quality docs parse worse than sending the image to a vision model. Accepted.
- Extracted text still leaves the phone when AI is used; user sees this before sending.
- Backups: see 0011 for how documents are handled on export.

## Alternatives
- Send file to a vision model: better extraction, breaks the rule.
- Store docs in SQLite as blobs: bloats DB, complicates export.
