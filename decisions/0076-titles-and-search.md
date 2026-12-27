# ADR-0076: More titles of a series, and search

- Status: Accepted
- Date: 2026-12-27

## Context

A manga is known by several titles: English, Japanese in kanji, and Japanese in Latin letters. The database has room for one, which comes from the folder (ADR-0065). People look for a series by the title they know, on a keyboard that may not have the letters of that title.

`ComicInfo.xml` has a field for another series title, but it doesn't say in which language it is.

## Decision

**Titles**

- The main title stays as it is. It comes from the folder, it is the name shown in lists, and the series is sorted by it.
- A series can have any number of additional titles in a table of their own. Each has its text, its language and its source.
- The language is a BCP 47 tag, which can also hold the script: `en`, `ja`, or `ja-Latn` for Japanese in Latin letters. It can be unknown.
- In stage 2 an administrator adds and deletes them through the API, and their source is `manual`. The scanner never changes them. We don't read them from `ComicInfo.xml`.
- A source of metadata that comes later may change only the titles it added itself. Titles added by hand stay.
- The same text is saved once for a series.

**Search**

- `q` in the list of series looks in the main title and in all additional ones. A series is in the results once.
- `q` in the list of works looks in the titles of works.
- The typed text can be anywhere in the title, and one character is enough. This also works for Japanese, which has no spaces.
- Before comparing, both sides are simplified:
  - lowercase, and Latin letters without accents, also `ł` as `l` and `ß` as `ss`, as in sorting
  - full-width and half-width characters as normal ones
  - without spaces and punctuation, so `moonlantern`, `moon lantern` and `Moon-Lantern` are the same; a title made only of punctuation keeps it
- Marks in other scripts stay, because there they change the sound: `か` and `が` are different.
- The simplified title is saved next to the original one.
- Results are in the same order as the list without `q`.

**Access**

- A profile finds only series and works that have a file in one of its libraries (ADR-0033). An additional title doesn't reveal a series from another library.

## Options considered

- Columns for an English, a Japanese and a romanised title: simpler, but a Korean or French title has no place.
- A separate field for the script: BCP 47 already has it, and two fields could contradict each other.
- The full-text index of SQLite (FTS5): faster in millions of rows. Going through 63,197 names took 11 to 13 ms on a laptop without it. Its index for fragments also doesn't help with one or two characters, which are common in kanji.
- Keep spaces and punctuation: exact, but it fails on titles that people write in several ways.
- The best matches first: better for short queries, but it needs rules for what is best. The order can change later without breaking clients, because they don't look inside the cursor.

## Consequences

- Until a source of metadata exists, a search in kanji finds only series whose main title has them or that got such a title by hand.
- `toko` finds "Tōkō", but `toukou` doesn't. That spelling needs a title of its own.
- Without spaces, a query can also match the end of one word and the start of the next. That is rare and only adds a result.
- When the rules of simplifying change, the server has to compute the saved titles again.
- Changing the main title by hand isn't part of this decision, because the scanner would change it back.
