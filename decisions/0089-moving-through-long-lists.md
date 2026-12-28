# ADR-0089: Moving through long lists

- Status: Accepted
- Date: 2026-12-28

## Context

A library can have thousands of series, and a series hundreds of volumes and chapters. The API sends lists in parts, and each part starts where the previous one ended (ADR-0071). To get to "S", a person has to scroll through everything before it, and the app has to load it.

## Decision

**In the app**

- At the right edge of a long list there is a strip: letters for series, and ranges of numbers for the volumes and chapters of a series. Dragging along it, or touching one place, moves the list there at once.
- A bubble next to the finger says where the list is and how much is there, such as "M, 124 series" or "Volumes 41–50, 10 volumes". The strip marks the same place during ordinary scrolling.
- The strip shows only letters and ranges that have something. When there isn't enough height for all of them, some become dots, which work the same way.
- Volumes and chapters have separate ranges.
- For a keyboard and a screen reader the whole strip is one slider: arrows move by one place, Home and End to the ends. The strip is 48 dp wide, and the covers don't go under it.
- A list that fits in a few screens has no strip.
- The list has its full length from the start. Places that aren't loaded yet are empty covers, and only the places where the list stops are loaded.

**In the API**

- `GET /api/v1/series/letters` has the same filters as the list of series. Each item has a letter, how many series there are and a cursor.
- `GET /api/v1/series/{id}/ranges` does the same for the works of a series. Each item has the unit, the first and the last number, how many works there are and a cursor.
- The cursor is an ordinary one: sent to the list of series, or to the list of works of that series, it gives the part that starts there. Clients still don't look inside.
- Letters follow the order of the list, which ignores accents (ADR-0076), so "Ł" is in "L". Everything before "A", which is digits and symbols, is in `#`. Everything after "Z", which is other scripts, is in `…`.
- The server chooses the size of a range from 10, 20, 50, 100 and so on, so that one unit has at most 15 of them. Works without a number are in one range without numbers.
- Chapters and numbers of an unknown unit are sorted together (ADR-0067), so they share ranges. The unit of those is chapter when the series has any marked chapter.

## Options considered

- **Load the whole list at once:** no change in the API, but dozens of requests before the first jump.
- **Page numbers or an offset:** any place could be loaded directly, but a new series moves all the others (ADR-0071).
- **A parameter such as `letter=M`:** needs a second one for numbers, and a list that starts there still needs a cursor to go on.
- **A heading above each letter:** clear, but rare letters would leave rows that are almost empty.
- **A plain scroll bar:** it says nothing about where to stop.
- **A separate place for each script, such as kana or Cyrillic:** useful in a library with many such titles. It can come later without changing the API, because the server chooses the letters.

## Consequences

- The app knows how long a list is before it loads it, so the scroll bar of the browser doesn't jump.
- To show the end of a letter with hundreds of series, the app loads the parts of that letter in order.
- When the library changes between the requests, the counts can differ from the list. The app then asks for the letters again.
- An older server doesn't have these addresses. The release that needs them raises the oldest server that the app works with (ADR-0088).
- The covers on a phone get a little narrower.
- We measure both requests on a library with 60,000 files before merging.
