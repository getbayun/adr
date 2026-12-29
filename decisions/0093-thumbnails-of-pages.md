# ADR-0093: Thumbnails of pages

- Status: Proposed
- Date: 2026-12-29

## Context

The reader has thumbnails of pages that lead to any page (ADR-0090), and a small one belongs above the slider while someone moves it. The server only makes thumbnails of covers, in advance, and keeps them for good (ADR-0074). Doing the same for every page would be too much: a comic has 200 pages where it has one cover. At about 80 ms and 30 KB each, as covers take, 63,000 comics would need about 12 days of work of one core and about 380 GB.

## Decision

**Server**

- The server makes the thumbnail of a page when a client asks for it, from the page in the archive. It is a JPEG in the `small` size of ADR-0074, 240 × 360 pixels, with the same formats and memory limits. A page keeps its proportions, and only one that is more than twice as tall as wide is cut to its top.
- The server doesn't store it. The answer has an `ETag`, so a client that has it already gets a short answer without any work.
- One such thumbnail is made at a time on the whole server. Pages that people read have their own queue and don't wait for thumbnails.
- When the client doesn't wait any more, because someone scrolled past, the server skips it.
- A page without a thumbnail, such as AVIF, gets an error that says so.

**App**

- "Thumbnails" in the menu of the reader opens all pages as a grid, at the current page. A tap goes there, with the way back that every jump has.
- While someone moves the slider, a bubble shows the number at once and the thumbnail when the finger stops for a moment.
- The app asks only for what is on the screen, and keeps the thumbnails while the comic is open. A browser keeps them longer.
- Where there is no thumbnail, there is the number of the page.
- A screen reader gets the grid as buttons with page numbers.

## Options considered

- **All in advance, as with covers:** always fast, but it needs the time and space above, mostly for pages that nobody looks for.
- **Made when asked and kept in the cache folder:** faster the second time, but the folder then needs a size limit and rules for deleting. It can be added later without a change for clients.
- **The app gets whole pages and makes them smaller:** no work for the server, but a grid of 20 pages would download tens of megabytes on a phone.

## Consequences

- The first grid of 20 pages takes about 2 seconds on a processor such as the one from ADR-0074, and more on a small home server. The numbers are there at once.
- The disk of the library has to work, but someone is reading from it anyway.
- We measure it on the test server. When it is too slow, we add the cache folder.
