# ADR-0023: EPUB support on the server

- Status: Proposed
- Date: 2026-12-26

## Context

EPUB is a ZIP archive with HTML, CSS and sometimes JavaScript. It comes from untrusted sources. Text layout depends on the screen, so it has to happen in the app.

## Decision

- The server sends the whole EPUB file. The reader works on a local copy, so offline mode needs no separate path.
- The scanner reads OPF metadata, the cover, the resource order and the table of contents. It also stores the text length of each resource in the manifest, so that `fraction` is computed the same way on every device.
- Scripts in the EPUB are disabled, and the content has no access to the network or the token.
- The same ZIP limits apply as in ADR-0017.

## Options considered

- Sending individual resources: a faster start in the browser, but foreign HTML would run on the server's domain. Possible later, from a separate domain.
- Splitting into pages on the server: impossible without knowing the screen.

## Consequences

- A simple API and a good offline mode.
- Large EPUBs with images open more slowly the first time.
- Interactive EPUBs won't work fully.
