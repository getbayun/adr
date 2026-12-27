# ADR-0059: A universe connects series of different kinds

- Status: Accepted
- Date: 2026-12-26

## Context

One world can span many series. "Clockwork Harbor" is books, audiobooks, a magazine and comics. A relation from ADR-0039 connects only two series, and a collection belongs to a profile.

## Decision

- A **universe** (`universe`) is a catalogue entry shared across the server. It connects any number of series and of works without a series.
- A series or work can belong to several universes.
- The universe screen groups content by kind: comics, books, audiobooks, magazines, podcasts.
- An administrator creates and edits a universe. The scanner and metadata can only suggest one.
- A profile sees only items from its libraries. A universe without visible items is hidden.
- Progress, shelf and trackers stay with series and works.
- The tables and screen come in stage 4.

## Options considered

- One series with everything: mixes the numbering of books, comics and the magazine, so it breaks sorting and trackers.
- A network of relations between series: with ten series that means 45 connections to maintain.
- A collection: belongs to a profile, so everyone would create it from scratch.
- Nested universes: more exact, but they complicate the screen. A possible extension.

## Consequences

- The ebook and audiobook of the same book are still one work, not two items in a universe.
- Similar titles aren't connected automatically, because they often belong to different worlds.
- The tables are separate, so they don't change the main model.
