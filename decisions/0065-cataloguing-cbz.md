# ADR-0065: How a CBZ file gets into the catalogue

- Status: Accepted
- Date: 2026-12-26

## Context

The scanner has to turn a file into a series, a work and an edition (ADR-0007). When the name of a series decides which files belong together, two problems follow: different series with the same name are joined, and one series falls apart when a few files spell its name differently. People already sort their comics into folders, usually one folder for each series. Metadata and file names are much less reliable, especially in comics.

## Decision

**The folder decides what belongs together. Metadata only describes it.**

Every new file becomes a new work with one edition and one CBZ rendition.

File names are messy, so the exact patterns live in the code and its tests, and the examples here only illustrate the rules. A new pattern that follows these rules doesn't need a new ADR.

**Series**

- One folder is one series: the folder that directly contains the file.
- `Series` in `ComicInfo.xml` can only give the title. It never moves a file to another series and never splits a folder.
- The exception is the library's root folder, where loose files of many series lie together. There, files of the same library with the same `Series` form a series. A file without it has no series.
- The scanner never joins two folders, also when their names are the same. The server may suggest it, and the administrator decides.
- The database remembers which folder leads to which series. When the administrator joins two folders, both lead to one series, and a rescan keeps that.
- When a folder is renamed or moved, its series goes with it: a folder that isn't known yet and receives files moved from a folder that no longer has any takes over its series.
- A file moved to another folder joins the series of that folder. A work whose series was set by hand stays where it was put.

**Title of the series**

The title is only what people see. Changing it never changes which files belong to the series. The first source that gives a title wins:

1. A correction made by hand.
2. `Series` from `ComicInfo.xml`, when all files in the folder that state it agree.
3. The names of the files, when the part before the number is the same in all of them and is the folder's name with something added. People shorten folder names because of the limit on the length of a path in Windows.
4. The folder's name.

Text in brackets is left out of names, because it usually describes the scan. A year stays, so "Harborwatch (2016)" keeps its title.

Example: the folder `Marooned in a Lighthouse Kitchen (Digital) (Scan, Group)` holds files such as `Marooned in a Lighthouse Kitchen - My Crew Sailed Off Without Me, But Thanks to an Endless Pantry I Got LVL 9999 Soup and Am Out For Dessert c098 (2024) (Digital) (Group).cbz`. The title is the long one from the files, and the number is 98.

**Number in the series**

1. `Number` from `ComicInfo.xml`.
2. `Volume` from `ComicInfo.xml`, when it doesn't look like a year (1900–2100).
3. The file name, only when it is unambiguous:
   - Text in brackets is left out first, so tags such as `(c2c)` ("cover to cover") or `(2016)` mean nothing. Then the folder's name is left out from the beginning.
   - A number counts only as a separate word. It can follow `#`, `c`, `ch`, `chapter`, `no` or `nr`, and a number marked this way wins over others.
   - `v2`, `vol 2` and similar can mean a volume, a run of the series or a version of the scan. They count only when a folder has at least two files, each has a different one and none has another number. `r2` (revision) and `f2` (fix) never count. A year and the total in "3 of 6" don't count.
   - When exactly one number is left, it is the number.
4. Otherwise the work has no number. It is sorted by its file name in natural order, so 2 comes before 10.

| File in the folder "Senvar" | Number |
|---|---|
| `Senvar 003 (2012) (c2c).cbz` | 3 |
| `Senvar #10.5.cbz` | 10.5 |
| `Senvar v2 003.cbz` | 3 |
| `Senvar c012 v03.cbz` | 12 |
| `Senvar 003 r1.cbz`, `Senvar 003 f2.cbz` | 3 |
| `Senvar 03 (of 06).cbz`, `Senvar 03 of 06.cbz` | 3 |
| `Senvar c001.2.cbz` | 1.2 |
| `Senvar c2c.cbz` | none |
| `Senvar v03.cbz` alone | none |
| `Senvar v01.cbz` and `Senvar v02.cbz`, nothing else | 1 and 2 |
| `Senvar 2016 Annual.cbz` | none |
| `Senvar 1 2.cbz` | none |
| `100 Lanterns 05.cbz` in the folder "100 Lanterns" | 5 |

**Parts of a chapter and specials**

- A chapter can be split into parts, such as `c001.1` and `c001.2`. Each part is a work with its own number, sorted by that number.
- A lone `.5`, such as `c010.5` without any other decimal part of chapter 10, is a special: bonus pictures, a note about a break and so on. Next to `c010.1` it is an ordinary part.
- Any other lone decimal, such as `c010.1`, is an ordinary chapter, because its next part may still arrive.
- Whether a work is a special isn't saved. It is computed from the numbers in the series when it is needed, so a new file can change it. What it means for chapter counts and trackers is decided with them.

**Revisions of a scan**

- Two files in one folder are revisions of one comic when their names are the same apart from a revision marker after the number: `r2`, `f2` or `v2`, also in brackets. No marker means the first one. So `Senvar 003.cbz` and `Senvar 003 r2.cbz` are one comic, and `Senvar v1 003.cbz` and `Senvar v2 003.cbz` are two.
- The newest revision always wins, and the scan reports a warning. The catalogue has one work with one rendition, and the older file is saved as replaced by the newer one. Progress stays with the rendition (ADR-0008).
- It works the same when the older file is already gone. When the newest file disappears, the next newest takes its place.
- Files with the same number and other differences in their names stay separate works, each with its own progress, and the scan reports a warning. The same goes for different markers, such as `r2` and `f1`, because their order isn't known.

**Works without a number**

- There is no separate type for a one-shot. Whether something is a series is computed from what the folder holds, in the same way for every kind of content.
- A folder with one work without a number is shown as a single title. When more files arrive, it is shown as a series, and progress stays.
- A folder with many works without numbers is a series sorted by file name.
- A setting that marks a folder as a collection of separate titles can be added later. It would belong to the connection between the folder and its series, so the model doesn't change.

**Work and edition**

- The work's title is `Title`. Without it, it is the file name without the extension.
- The edition takes `LanguageISO`, `Publisher` and the date from `Year`, `Month` and `Day`. Everything else about the edition stays empty (ADR-0026).
- The kind is `magazine` in a magazine library and `comic` in any other (ADR-0021).
- `Manga` with the value `YesAndRightToLeft` is saved in the manifest as the reading direction, so that the reader can use it later without opening the file.

**Rescan**

- The title of the series, the numbers and the revisions are computed again from the current files of a folder whenever one of them changes.
- When the content or the path of a file changes, its title, number and edition data are read again. Fields in `locked_fields` stay (ADR-0026).
- A damaged file, or one whose `ComicInfo.xml` can't be read, keeps the data it already had.
- `work`, `series` and the place of a work in a series can't be locked yet. They have to get a lock in the same change that lets people edit them.
- The scanner doesn't delete a series that became empty. The catalogue hides it, just as it hides a work without files.

## Options considered

- The name of the series from `ComicInfo.xml` decides: works for carefully tagged files. One different spelling splits a series, and two series with the same name are joined.
- Metadata splits a folder when its files disagree: helps with folders that hold several series, but one wrong tag would split a good series. Marking a folder as mixed by hand can be added later.
- Always taking `v2` from the file name as the volume: right for most manga, wrong for many comics. No number is easier to correct than a wrong one.
- The top folder of the library as the series: handles subfolders, but fails when the top level is a publisher or an author.

## Consequences

- A library with one folder for each series works without any metadata, and bad metadata can't break it.
- Subfolders such as "Specials" become separate series until the administrator joins them.
- Several series in one folder become one series until the files are sorted into folders or moved by hand.
- The title and numbers depend on all files in a folder, so a new file can change them for the whole folder.
- Unrelated one-shots kept in one folder become one series until they are sorted or the setting above exists.
- An ebook and an audiobook of one series meet only after the administrator joins their series.
- A new table connects folders with series, and `file` gets a column for the file that replaces it.
- A revision marker makes a replaced file certain, so step 5 of ADR-0008 (a suggestion for the administrator) isn't needed for it.
- Two different comics whose names differ only by a marker after the number would be joined. The warning lets the administrator notice it.
- `AlternateSeries` and story arcs aren't read yet.
