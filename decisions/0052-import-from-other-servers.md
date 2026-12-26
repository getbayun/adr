# ADR-0052: Import from other servers

- Status: Proposed
- Date: 2026-12-26

## Context

Need 28: move progress, ratings and lists from Komga, Kavita, Audiobookshelf or BookOrbit.

## Decision

- We use only the other server's documented API, with the user's token. We don't read its database or code.
- Matching by path, then by identifiers and title. Uncertain matches go to manual confirmation.
- First a preview of the changes, then the write. An import doesn't move progress back.

## Options considered

- Reading the other server's database: faster, but requires learning its internals, which conflicts with ADR-0002.

## Consequences

- An import covers only what the API provides.
- Each server is a separate adapter.
