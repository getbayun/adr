# ADR-0086: Progress in lists, and what to read next

- Status: Accepted
- Date: 2026-12-28

## Context

The API sends progress only with a single comic (ADR-0077). To show it in the library, the app would have to ask about every volume of every series. The app also needs a short list on its first screen that leads back to what a person reads.

## Decision

**Series in a list**

- The server sends how many works of the series are read, next to how many there are. The app shows it as text, "4 of 11 read", and as the length of the bookmark (ADR-0030).
- Only works that the profile can open count, on both sides. With a filter by library, only works from that library count.

**Works in a list**

- The server sends the place, the share, whether the work is read, the time, the rendition they come from and the number of its pages.
- A work can have several editions and formats. The place comes from the one that was used last. The work is read when any of them is read.

**Continue reading**

- It is a list of its own in the API, in the same shape as the others (ADR-0071), with the latest activity first.
- A series is in it at most once, and so is a work. The last work that the profile opened in the series decides:
  - If it is started, it is shown itself. Reading a finished work again counts as started, as long as the history has an open reading of it.
  - If it is read, the next work after it that isn't read is shown. It may be started already.
- "Next" follows the order of the series and stays in one unit: after a volume comes a volume, after a chapter a chapter (ADR-0067).
- A work without a series is shown only when it is started.
- A series with nothing left to read isn't in the list. It comes back when a new volume appears.
- A work marked as not read doesn't count as opened.
- Like all progress, only the profile sees it.

## Options considered

- **The app counts progress itself:** no change in the server, but hundreds of requests for one screen.
- **Only works that are started:** simple, but a series disappears after each finished volume, just when the next one is wanted.
- **The first work that isn't read, from the start of the series:** someone who began with volume 5 would always get volume 1.
- **Every started work, also several in one series:** exact, but one series could fill the screen.
- **Share of pages instead of works for a series:** more precise, but "4 of 11 read" is easier to understand, and volumes have different editions.
- **Hiding a series from the list by hand:** useful for something a person gave up on. It needs its own place in the database and can come later without changing the rest.

## Consequences

- When a series has the same content as volumes and as chapters, both count, so a person who reads only volumes never gets to the end. The connection between them comes with coverage (ADR-0026).
- Volumes that were read in a collected edition still count as not read and can be shown as next. ADR-0026 says that they shouldn't, and this comes together with editions in the app.
- A look at one page of an old volume moves its series to the front of the list.
- With the history turned off, reading again isn't recognised, so the next work is shown instead.
- The lists of series and works do more work for each request. We measure it on a library with 60,000 files before merging.
- This ends the last sentence of ADR-0077, that series don't show how much of them is read.
