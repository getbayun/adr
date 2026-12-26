# ADR-0030: Visual language of the app

- Status: Proposed
- Date: 2026-12-26

## Context

The app should stand out visually and show what others lack: editions and progress in different formats. ADR-0002 forbids copying the look of existing apps.

## Decision

The component base is Material 3 Expressive (ADR-0035), and our own motif is the bookshelf:

- A **red bookmark** on the cover shows progress by its length. There is always text next to it, such as "Volume 4 of 11".
- **Edges behind the cover** mean several editions: one edge is two editions, two edges are three or more.
- **Covers stand on a common baseline** and keep their proportions: comic 2:3, ebook 18:25, audiobook square. We don't crop a real cover if it differs slightly.
- Colours: background `#E4EBE7`, surface `#F6FAF7`, text and main buttons `#0E2F2B`, bookmark `#C8321F`. Red is reserved for progress.
- Red isn't used for text: on the background it has a contrast of 4.4:1, below the 4.5:1 that ADR-0063 requires. The bookmark has a light outline so that it stands out on any cover.
- Type: Sofia Sans, with Sofia Sans Condensed for headings. Fonts are bundled with the app, not downloaded.

## Options considered

- Material without our own motif: the least work, but no character of its own.
- A thin bar under the cover and a badge with the number of editions: clear, but typical.

## Consequences

- Mostly the cover widget needs our own code. The rest are standard widgets with a theme.
- A screen reader must get progress and the number of editions as text.
- The bookmark covers part of the cover. To be checked on real covers in stage 4.
- A dark theme for the whole app isn't designed yet.
