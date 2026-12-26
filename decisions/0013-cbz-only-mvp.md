# ADR-0013: CBZ-only MVP

- Status: Accepted
- Date: 2026-12-26

## Context

The full scope of three applications took their communities years of work. We need a small, usable product.

## Decision

The MVP supports only CBZ with ComicInfo.xml. The model and API are ready for EPUB, PDF and audio from the start (ADR-0020). The MVP is done when the owner scans his own library, reads in Mihon, and saved progress survives moving a file.

## Options considered

- Start with audiobooks: a stronger differentiator, but it needs our own player right away.
- Start with EPUB: the hardest reader.
- CBR right away: UnRAR has its own license with restrictions.

## Consequences

- Quick validation of the scanner, model and API.
- The differentiating features appear only in stages 4–8.
- For now, CBR files have to be converted outside the app.
