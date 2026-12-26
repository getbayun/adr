# ADR-0049: MOBI, AZW3 and FB2

- Status: Open
- Date: 2026-12-26

## Context

Need 31. These are three different formats, and some files have DRM.

## Decision

- [to be made before stage 10]

## Options considered

- Our own parsers: full control, a lot of work.
- Conversion to EPUB in the cache: one reader, but we need a tool allowed by ADR-0016.
- Asking users to convert files themselves: no work, less convenient.

## Consequences

- We don't circumvent DRM in any variant.
- The model already has room for them, because `format` has no constraint in the database.
