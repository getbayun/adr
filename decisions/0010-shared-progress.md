# ADR-0010: Shared progress for ebooks and audiobooks

- Status: Proposed
- Date: 2026-12-26

## Context

Switching between reading and listening to the same book is meant to set the project apart.

## Decision

A **chapter map** connects two renditions of one work, also from different editions. The first version takes the user to the start of the matching chapter. The map uses the shared table of contents from ADR-0007. It is created automatically, and the user can correct it. A jump always needs confirmation.

## Options considered

- Converting percentages: drifts because of introductions, footnotes and the narrator's pace.
- Sentence-level matching: the best result, but it needs transcription and alignment of text with the recording.

## Consequences

- Works without speech models and on weak hardware.
- Doesn't work for renditions without chapters.
- Comes only in stage 8. More precise matching will have its own ADR.
