# ADR-0070: A table of pages and permanent IDs

- Status: Proposed
- Date: 2026-12-27

## Context

**Pages.** ADR-0007 keeps the list of pages in `manifest_json`, inside the row of the file. It is most of the database, and SQLite goes through it even when a query needs only the path. In a trial at the scale of 63,000 comics, with an assumed number of pages, reading all files took 1.1 s, and 0.17 s with the list outside the table. The scanner does this after every change in a folder.

The reader also needs the dimensions of each page, for spreads and long strips. The cover says nothing about them: it can have a different size and quality than the rest.

**IDs.** SQLite can give the number of a deleted row to a new one. The scanner deletes a work when it joins two versions of one comic. A client such as Mihon remembers addresses, so it could then show a different comic.

## Decision

**Pages**

- Every page is a row in the table `page`: the file, the number of the page from 0, the place in the archive, the name, the width and the height.
- The width and height are empty until they are known. They are read from the header of the image, never guessed from the cover or another page.
- The server reads the dimensions of the cover and a few next pages when it creates the thumbnail, and the rest in the background when someone first opens the comic. Reading them for the whole library in advance would take many hours on a spinning disk.
- A page whose header can't be read stays without dimensions and can still be opened.
- This replaces the sentence about pages in ADR-0007. `manifest_json` goes away, and the reading direction it also held becomes a column of the file. Other formats decide how to save their technical data in their stages.

**IDs**

- An ID that was used once is never given to another row. Every table with its own `id` uses `AUTOINCREMENT`.

## Options considered

- One JSON list in a table of its own: as fast for whole lists, but a change of one page rewrites all of it, and SQL doesn't check the values.
- Random IDs (UUID): unique also across servers, but larger in every table and index, and nothing needs that now.
- Never deleting rows: keeps the IDs, but every query would have to leave out the dead ones.

## Consequences

- In the same trial, 6.3 million pages took 400 MB, and reading all pages of one comic took about 0.3 ms.
- The first scan of a large library writes millions of rows.
- The API can return a comic whose pages have no dimensions yet, so clients have to handle that.
- After restoring an older backup, the numbers given since that backup can be used again. Clients should then refresh their data.
- No real database exists yet, so the existing migrations are changed in place.
