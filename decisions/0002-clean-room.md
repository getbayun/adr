# ADR-0002: Clean room

- Status: Accepted
- Date: 2026-12-26

## Context

The project covers features of Komga (MIT), Kavita and Audiobookshelf (GPL-3.0). The owner rules out forks and ports. He helped with the Kavita extension for Mihon, using the API documentation and not the server code.

## Decision

- We don't read or copy the code of these projects. To keep things simple, this also covers Stump and Grimmory.
- Our sources are public documentation, format specifications and observing a running app.
- We record where requirements come from in `PROVENANCE.md`.
- We don't copy icons, texts, screen layouts or names.
- AI gets our own specification, never a request to "do it like X".

## Options considered

- Fork or port: faster, but with someone else's architecture and, for GPL code, their license.
- A client for an existing server: less work, but without our own data model.

## Consequences

- Free choice of license and architecture.
- With one person, this is strictly speaking an independent implementation, not a clean room with two teams.
- AI may have seen this code in its training data, so we check larger pieces for similarity.
- A commercial release would need legal advice first.
