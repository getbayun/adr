# ADR-0075: Pages for devices without JPEG XL

- Status: Proposed
- Date: 2026-12-27

## Context

The server sends the original image of a page (ADR-0017). Some comics have pages in JPEG XL, and not every device can show them. Mihon can since version 0.17.0.

## Decision

- The original stays the default. The server never changes a page on its own.
- A client that can't show JPEG XL will be able to ask for the page as JPEG in the request. The server then converts that page, with the memory limits from ADR-0074.
- `Content-Type` tells the client the format of every page.
- We write the code when the first client needs it. Until then the server has no such option.

## Options considered

- Choosing by the `Accept` header: standard, but apps and libraries often send `*/*` or leave out formats they know, so a page could lose quality without anyone knowing.
- Converting during the scan: ready at once, but it takes a lot of space and time for something that may never be used.
- Never converting: simplest, but older devices couldn't show such comics at all.

## Consequences

- Nothing changes for clients now.
- Converting a page will cost the server time and memory, so it will need a limit like the one for thumbnails.
