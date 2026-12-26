# ADR-0048: Text synchronized with a recording

- Status: Proposed
- Date: 2026-12-26

## Context

Needs 21 and 22. The EPUB standard describes audio overlays (Media Overlays) that connect text fragments with times in a recording.

## Decision

- When an EPUB has an overlay, the reader highlights text in time with the recording.
- The same overlay allows precise switching between text and recording. Without it, the chapter map from ADR-0010 applies.
- The server doesn't create overlays itself.

## Options considered

- Transcription and alignment on the server: works for any pair of files, but is too heavy for a NAS.

## Consequences

- Depends on the engine from ADR-0024, so it comes in stage 10.
