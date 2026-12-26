# ADR-0065: How a CBZ file gets into the catalogue

- Status: Proposed
- Date: 2026-12-26

## Context

The scanner has to turn a file into a series, a work and an edition (ADR-0007). When the name of a series decides which files belong together, two problems follow: different series with the same name are joined, and one series falls apart when a few files spell its name differently. People already sort their comics into folders, usually one folder for each series. Metadata and file names are much less reliable, especially in comics.

## Decision

**The folder decides what belongs together. Metadata only describes it.**

Every new file becomes a new work with one edition and one CBZ rendition.

**Series**

- One folder is one series: the folder that directly contains the file. Its title is the folder's name.
- `Series` in `ComicInfo.xml` never moves a file to another series and never splits a folder.
- The exception is the library's root folder, where loose files of many series lie together. There, files of the same library with the same `Series` form a series. A file without it has no series.
- The scanner never joins two folders, also when their names are the same. The server may suggest it, and the administrator decides.
- The database remembers which folder leads to which series. When the administrator joins two folders, both lead to one series, and a rescan keeps that.
- When a folder is renamed or moved, its series goes with it: a folder that isn't known yet and receives files moved from a folder that no longer has any takes over its series.
- A file moved to another folder joins the series of that folder. A work whose series was set by hand stays where it was put.

**Number in the series**

1. `Number` from `ComicInfo.xml`.
2. `Volume` from `ComicInfo.xml`, when it doesn't look like a year (1900–2100).
3. The file name, only when it is unambiguous:
   - Text in brackets is left out first, so tags such as `(c2c)` ("cover to cover") or `(2016)` mean nothing. Then the folder's name is left out from the beginning.
   - A number counts only as a separate word. It can follow `#`, `c`, `ch`, `chapter`, `no` or `nr`, and a number marked this way wins over others.
   - `v2`, `vol 2` and similar never count, because in comics they can mean a volume, a run of the series or a version of the scan. `r2` (revision) and `f2` (fix) never count either. A year and the total in "3 of 6" don't count.
   - When exactly one number is left, it is the number.
4. Otherwise the work has no number. It is sorted by its file name in natural order, so 2 comes before 10.

| File in the folder "Saga" | Number |
|---|---|
| `Saga 003 (2012) (c2c).cbz` | 3 |
| `Saga #10.5.cbz` | 10.5 |
| `Saga v2 003.cbz` | 3 |
| `Saga c012 v03.cbz` | 12 |
| `Saga 003 r1.cbz`, `Saga 003 f2.cbz` | 3 |
| `Saga 03 (of 06).cbz`, `Saga 03 of 06.cbz` | 3 |
| `Saga c2c.cbz` | none |
| `Saga v03.cbz` | none, sorted by name |
| `Saga 2016 Annual.cbz` | none |
| `Saga 1 2.cbz` | none |
| `100 Bullets 05.cbz` in the folder "100 Bullets" | 5 |

**Two files with the same number**

- They stay two works in the series, each with its own progress, sorted by file name. They can be two revisions of a scan, but also two different comics, and the name doesn't say which one is better.
- When a new revision takes the place of a file that is gone, ADR-0008 applies: it is a new file, the old progress stays, and the administrator can confirm that it is the same comic. Then the progress moves.

**Work and edition**

- The work's title is `Title`. Without it, it is the file name without the extension.
- The edition takes `LanguageISO`, `Publisher` and the date from `Year`, `Month` and `Day`. Everything else about the edition stays empty (ADR-0026).
- The kind is `magazine` in a magazine library and `comic` in any other (ADR-0021).
- `Manga` with the value `YesAndRightToLeft` is saved in the manifest as the reading direction, so that the reader can use it later without opening the file.

**Rescan**

- When the content or the path of a file changes, its title, number and edition data are read again. Fields in `locked_fields` stay (ADR-0026).
- A damaged file, or one whose `ComicInfo.xml` can't be read, keeps the data it already had.
- `work`, `series` and the place of a work in a series can't be locked yet. They have to get a lock in the same change that lets people edit them.
- The scanner doesn't delete a series that became empty. The catalogue hides it, just as it hides a work without files.

## Options considered

- The name of the series from `ComicInfo.xml` decides: works for carefully tagged files. One different spelling splits a series, and two series with the same name are joined.
- Metadata splits a folder when its files disagree: helps with folders that hold several series, but one wrong tag would split a good series. Marking a folder as mixed by hand can be added later.
- Taking `v2` from the file name as the volume: right for most manga, wrong for many comics. No number is easier to correct than a wrong one.
- The top folder of the library as the series: handles subfolders, but fails when the top level is a publisher or an author.

## Consequences

- A library with one folder for each series works without any metadata, and bad metadata can't break it.
- Subfolders such as "Specials" become separate series until the administrator joins them.
- Several series in one folder become one series until the files are sorted into folders or moved by hand.
- Manga named `v01`, `v02` without `ComicInfo.xml` is in the right order but has no numbers. We should come back to this before trackers (stage 5), because they need the number of a volume.
- An ebook and an audiobook of one series meet only after the administrator joins their series.
- A new table connects folders with series.
- `AlternateSeries` and story arcs aren't read yet.
