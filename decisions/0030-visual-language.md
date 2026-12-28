# ADR-0030: Visual language of the app

- Status: Accepted
- Date: 2026-12-28

## Context

The app should stand out visually and show what others lack: editions and progress in different formats. ADR-0002 forbids copying the look of existing apps.

## Decision

The component base is Material 3 Expressive (ADR-0035), and our own motif is the bookshelf:

- A **red bookmark** on the cover shows progress by its length. There is always text next to it, such as "Volume 4 of 11".
- **Edges behind the cover** mean several editions: one edge is two editions, two edges are three or more.
- **Covers stand on a common baseline** and keep their proportions: comic 2:3, ebook 18:25, audiobook square. We don't crop a real cover if it differs slightly.
- The app has a light and a dark theme from the first version and follows the system setting, which a person can override:

  | Role | Light | Dark |
  |---|---|---|
  | Background | `#E4EBE7` | `#0A1A18` |
  | Surface | `#F6FAF7` | `#142B27` |
  | Text | `#0E2F2B` | `#E4EBE7` |
  | Secondary text | `#3F5C55` | `#C3D6CD` |
  | Main button | `#0E2F2B` | `#BFD3C9` |
  | Text on the main button | `#F6FAF7` | `#0E2F2B` |
  | Bookmark | `#C8321F` | `#E2523F` |
  | Edges of more editions | `#47645C` | `#8FA9A0` |

- Red is reserved for progress. It isn't used for text, because on the light background it has a contrast of 4.4:1, below the 4.5:1 that ADR-0063 requires. The bookmark has a light outline so that it stands out on any cover.
- **Focus** is one ring in two colours, dark `#0E2F2B` and light `#F6FAF7` next to each other. One of them is visible on every background, including a cover. A red ring on a dark button would have only 2.7:1.
- The reader is dark in both themes. Its progress bar is `#E2523F` on a `#142B27` track, with a contrast of 3.9:1, and the page number is always there as text.
- Type: Sofia Sans, with Sofia Sans Condensed for headings. Fonts are bundled with the app, not downloaded.

## Options considered

- Material without our own motif: the least work, but no character of its own.
- A thin bar under the cover and a badge with the number of editions: clear, but typical.
- A dark theme later: less work now, but every finished screen would have to be corrected.

## Consequences

- Mostly the cover widget needs our own code. The rest are standard widgets with a theme.
- A screen reader must get progress and the number of editions as text.
- The bookmark covers part of the cover. To be checked on real covers in stage 4.
- Every screen is checked in both themes.
- Text has a contrast of at least 6:1 in both themes. A test in `packages/design` calculates it, so a changed colour can't break it unnoticed.
- Sofia Sans has the OFL-1.1 license, which ADR-0080 allows for fonts.
