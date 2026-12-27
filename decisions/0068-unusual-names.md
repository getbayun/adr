# ADR-0068: Brackets, volumes and ranges in names

- Status: Accepted
- Date: 2026-12-27

## Context

ADR-0065 leaves out text in brackets, and ADR-0067 keeps brackets inside a word. Some titles still lose a word: `The (Loud) Lighthouse Club (2022) (Digital) (Group)` becomes "The Lighthouse Club (2022)".

ADR-0065 and ADR-0067 accept `vX` as a volume only when no other file in the folder has a number, or when some files are marked as chapters. Real folders often hold volumes next to chapters without a marker (`v12` and `211`), a single `v01`, or a subtitle with a number (`v04 - Part 2`). Then volumes have no number, a wrong one, or look like revisions of one comic.

The rules below were tried on a real library of about 63,000 files, mostly manga. They gave a number to almost all files that lacked one, and no new mistakes were found.

## Decision

This changes how ADR-0065 and ADR-0067 read names. Their other rules stay.

**Brackets in the title**

Tags stand at the end of a name, so brackets belong to the title when text of the title comes both before and after them. They don't when:

- They are at the beginning, as in `[Group] Title`.
- They hold a year or a range of years, as in `Title (2012) Deluxe`.
- They hold a known scan tag, such as `Digital` or `c2c`. The list is in the code.
- They come after the number, as in `Title 003 (Fixed) The End`. A number that is a part of the title doesn't count here.
- Only a number, a range or a marker follows them, as in `Title (2-in-1) v01` or `Title (Fixed) v01-05`.

Text in such brackets never gives a number. The rule is the same for folders and files.

**Volumes**

- `v` with at least two digits, such as `v05` or `v12`, is always a volume, also when it is the only file or when other files have a number without a marker. It is never a revision. `v2` with one digit stays as in ADR-0065.
- A number right after it is the number of the comic, as in `Title v01 003`. A number after other text belongs to the subtitle, as in `Title v04 - Part 2`.
- A number before it belongs to the title, as in `Tavi 3 v01`.

**Chapters**

- The first marked number counts, and later numbers belong to the subtitle, as in `Title c004 - No. 4 Tea`.
- In `Title v03 c012-018` the file is volume 3, because it holds several chapters.

**Ranges and extras**

- `v01-02` and `c001-002` are one work with the number "1-2", sorted by the first number.
- `c017x1` is an extra of chapter 17: the number is "17x1", sorted right after 17.

**Revisions**

- `(f)` and `(r)` without a digit mean `f1` and `r1`.

**Numbers without a marker**

Next to volumes only, a number without a marker, such as `211`, has an unknown unit and is ordered with the chapters. The scan reports it only when other files in the folder are marked as chapters, as in ADR-0067.

## Examples

| Folder or file | Result |
|---|---|
| `The (Loud) Lighthouse Club (2022) (Digital) (Group)` | title "The (Loud) Lighthouse Club (2022)" |
| `Tidal ½ (2-in-1 Edition) v01 (2014)` | title "Tidal ½", volume 1 |
| `Senvar v12` and `Senvar 211` | volume 12 and number 211 |
| `Senvar v01` alone | volume 1 |
| `Senvar v04 - Part 2` | volume 4 |
| `Tavi 3 v02` in the folder `Tavi 3` or `Tavi` | volume 2 |
| `Senvar v01-02` | volume "1-2" |
| `Senvar c017x1` | chapter "17x1" |
| `Senvar c019` and `Senvar c019 (f)` | one comic, the second file wins |
| `Senvar v2 003` | number 3, as before |

## Options considered

- Keeping all brackets: scan tags would be in almost every title.
- Only a list of known tags: names of groups can't be listed.
- Reporting every number without a marker next to volumes: whole series are named this way, so the report would be too long to read.

## Consequences

- An unknown tag before more text, as in `Title (Fixed) Special`, stays in the title. It is visible and can be corrected by hand.
- A comic run written with two digits, such as `v02` for the second run, is taken for a volume. A number right after it still wins.
- Less common notations, such as `105#1` or `v18+1`, still give no number.
- Western comics were tested less than manga. The rules should be checked again on a larger collection of them.
