# ADR-0047: Bookmarks, highlights and notes

- Status: Proposed
- Date: 2026-12-26

## Context

Needs 9 and 23. One mechanism should work in text, on pages and in recordings.

## Decision

- A bookmark, highlight and note are one object with a start position and an optional end position from ADR-0009.
- A highlight also stores its text, so that it survives a file change and can be searched.
- Export to Markdown and JSON.
- Annotations are private to the profile.

## Options considered

- Separate tables for text and audio: twice the synchronization.

## Consequences

- Audiobook bookmarks come in stage 6, the rest in stage 8.
- A deletion has to sync too, so we store a deletion marker.
