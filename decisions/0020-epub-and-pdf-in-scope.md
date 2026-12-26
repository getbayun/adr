# ADR-0020: EPUB and PDF in scope

- Status: Accepted
- Date: 2026-12-26

## Context

The owner wants PDF and ebook support. It can come later, but the data model should be ready for it from the start.

## Decision

EPUB and PDF are in scope, after the MVP. The data model and API account for them from stage 0. The model test guards this: it saves CBZ, EPUB, PDF and an audiobook before the scanner exists.

## Options considered

- EPUB and PDF in the MVP: a longer road to the first usable version.
- A comics-only model and a later migration: a faster start, but a costly change to progress and the API.

## Consequences

- The first migration is slightly larger than CBZ alone requires.
- For now, ebook means EPUB. MOBI, AZW3 and FB2 need a separate ADR.
- Files with DRM are marked as unavailable. We don't circumvent protection.
