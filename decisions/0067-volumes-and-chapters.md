# ADR-0067: Volumes and chapters in one series

- Status: Proposed
- Date: 2026-12-27

## Context

A manga folder often holds collected volumes and the chapters that came out after them, for example `v01` to `v12` and `c212` to `c221`. By ADR-0065, `vX` counts only when no file in the folder has another number. Here the chapters have one, so the volumes get no number and stand after the chapters.

Volume 12 and chapter 12 are also different things, but the database saves only the number.

Folder names can state a range of years, such as `(2018-2026)`. ADR-0065 keeps a single year in the title and says nothing about ranges.

Some titles have brackets of their own, such as "Borrow-a-(Very Loud!)-Lighthouse". ADR-0065 leaves out all text in brackets.

## Decision

This adds to ADR-0065. Everything else there stays, except for the two changes marked below.

**Volume or chapter**

- A number in a series has a unit: volume, chapter or unknown.
- `c`, `ch` and `chapter` before the number mean a chapter. `v`, `vol` and `volume`, and the number taken from `Volume` in `ComicInfo.xml`, mean a volume. Any other number, also one from `Number`, has an unknown unit, unless the file name has the same number with a marker.
- **Change to ADR-0065:** a number marked as a chapter in the file name wins over `Volume` from `ComicInfo.xml`. In `c212.cbz` with `Volume` 12, the volume only says where the chapter belongs, so it is chapter 212. `Number` still wins over both.
- When at least one file in a folder is marked as a chapter, a file with only `vX` is volume X.
- In a folder without marked chapters, the cautious rule from ADR-0065 stays, because in comics `vX` can mean anything.
- In a series, volumes come first, then chapters together with numbers of an unknown unit, then works without a number.
- The warning about the same number treats an unknown unit as a chapter: `003` and `c003` cause it, and `v03` and `c003` don't.
- When a folder has marked chapters, the scan reports files whose name has a number without a marker, such as `003`, just as it reports skipped CBR files. They still go into the library, in order with the chapters. In a folder without marked chapters, a number alone is normal and isn't reported.
- The server doesn't guess which chapters a volume contains. When it is known, it goes to the coverage of the edition, which already has the same units (ADR-0026).

**Years**

- A range of years in the folder's name gives its first year: `Harbor Chronicle (2018-2026)` has the title "Harbor Chronicle (2018)".
- When `ComicInfo.xml` has no date, a single year in brackets in the file name is the date of the edition: `v10 (2025)` was published in 2025.
- The years of a series, from the oldest to the newest, are computed from the dates of its editions when they are needed. They aren't saved, and they don't say whether the series is finished.

**Brackets**

- **Change to ADR-0065:** brackets with text directly on both sides, without a space or `_`, belong to the title. In `Borrow-a-(Very Loud!)-Lighthouse (Digital) (Group)`, only `(Digital)` and `(Group)` are left out.

## Options considered

- Number the volumes after the chapters in one sequence: needs no unit, but the numbers would be made up.
- Volumes and chapters as two series: splits what the reader sees as one, against the rule that a folder is a series.
- Order by date: files from one year would have no order.
- Count `vX` as a volume in every folder: wrong for many comics (ADR-0065).

## Consequences

- `series_work` gets a column for the unit.
- Trackers can tell volumes from chapters.
- After the last volume, the next to read is the first chapter in the folder, also when chapters between them are missing.
- One comic in a folder with `c` before its number turns `vX` in the other names into volumes. The folder of a comic rarely has such names.
- The year in a file name can be the year of the scan. A date from `ComicInfo.xml` or a correction by hand wins.
