# ADR-0011: REST and OpenAPI

- Status: Accepted
- Date: 2026-12-26

## Context

Flutter, the Mihon extension in Kotlin and community tools will use the API.

## Decision

We design our own REST API under `/api/v1`. We generate OpenAPI from code (utoipa), and the Dart client from OpenAPI. We don't recreate endpoints or field names of Kavita, Komga or Audiobookshelf.

## Options considered

- GraphQL: flexible, but harder to cache and to use in extensions.
- gRPC: efficient, but awkward in a browser.
- Compatibility with an existing server's API: ready-made clients, but someone else's model and a conflict with ADR-0002.

## Consequences

- Client and server types stay consistent.
- CI detects unintended changes to `openapi.json`.
- Existing apps won't work without an extension or OPDS.
- OPDS arrives in stage 9 as a separate, simpler way in for e-readers. The Mihon extension uses REST, because OPDS wouldn't give it full functionality.
