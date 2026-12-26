# ADR-0022: PDF support

- Status: Proposed
- Date: 2026-12-26

## Context

PDF has fixed pages, so it fits the `page` position. Rendering on the server strains the CPU, and PDF libraries process untrusted files. MuPDF (AGPL) and Poppler (GPL) would each need a separate ADR (ADR-0016).

## Decision

- The server sends the original file with HTTP Range support. The app renders the pages.
- The server uses PDFium only for the cover, page count, metadata and table of contents.
- PDFium runs in a child process with time and memory limits. This is the exception to the single process in ADR-0015.
- A password-protected PDF gets the `password` state.

## Options considered

- All pages as images from the server: would work in Mihon, but loses text, search and sharpness, and strains the server. Possible later as an additional `pages` capability.
- A pure Rust parser: safer, but its rendering quality needs checking.

## Consequences

- Selecting and searching text works in the app.
- Mihon won't open PDFs at first.
- The Docker image contains a native library for each architecture.
- **To check in stage 7:** licenses and state of the PDFium packages for Rust and Flutter, and whether PDF text can reach a screen reader (ADR-0063).
