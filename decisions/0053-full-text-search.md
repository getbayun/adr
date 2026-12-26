# ADR-0053: Full-text search in books

- Status: Proposed
- Date: 2026-12-26

## Context

Need 18, our own idea.

## Decision

- We use FTS5 from SQLite, in a separate index file that can be deleted and rebuilt.
- The index is turned on separately for each library.
- A result leads to a position from ADR-0009 and is limited by the profile's access.

## Options considered

- A separate search engine: better quality, but another service.

## Consequences

- FTS5 doesn't handle Polish word forms. Prefix search that ignores diacritics is enough to start with.
- The index can be large, so the interface shows its size.
