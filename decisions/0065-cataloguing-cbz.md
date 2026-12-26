# ADR-0065: How a CBZ file gets into the catalogue

- Status: Proposed
- Date: 2026-12-26

## Context

The scanner has to turn a file into a series, a work and an edition (ADR-0007). `ComicInfo.xml` helps, but many files don't have it, and its `Volume` field means different things: a volume of a manga, or the year or number of a run of a US comic. Series are shared across the server, and different series can have the same title.

## Decision

Every new file becomes a new work with one edition and one CBZ rendition. The scanner never merges works on its own.

**Work and edition**

- The work's title is `Title`. Without it, it is the file name without the extension.
- The edition takes `LanguageISO`, `Publisher` and the date from `Year`, `Month` and `Day`. Everything else about the edition stays empty (ADR-0026).
- The kind is `magazine` in a magazine library and `comic` in any other (ADR-0021).
- `Manga` with the value `YesAndRightToLeft` is saved in the manifest as the reading direction, so that the reader can use it later without opening the file.

**Series**

- The series is `Series`. Without it, it is the name of the folder that contains the file. A file directly in the library's root folder has no series then.
- When `Volume` looks like a year (1900–2100), it becomes part of the series title, such as "Batman (2016)". This keeps runs of a US comic apart.
- A file joins an existing series when the title is the same, ignoring case and surrounding spaces, and the series already contains the same kind of content. Otherwise it gets a new series. So a novel and a manga with the same title stay apart.

**Number**

1. `Number`.
2. `Volume`, when it doesn't look like a year.
3. The last number in the file name, after leaving out text in brackets, so "Saga 03 (2012).cbz" is 3.
4. Otherwise none.

**Rescan**

- When the content of a file changes, the title, series, number and edition data are read again. Fields in `locked_fields` stay (ADR-0026).
- A damaged file, or one whose `ComicInfo.xml` can't be read, keeps the data it already had.
- `work` and `series` have no locked fields yet. They have to get them in the same change that lets people edit them.
- The scanner doesn't delete a series that became empty. The catalogue hides it, just as it hides a work without files.

## Options considered

- `ComicInfo.xml` only: no guessing, but a library without metadata would be a flat list of files.
- Folders only: predictable, but ignores data that people have already corrected.
- Series separate for each library: fewer wrong matches, but an ebook and an audiobook of one series could never meet (ADR-0007).
- `Volume` always as a separate series: right for US comics, but every volume of a manga would become a series.
- Reading more from file names, such as the title and the year: every group names files differently, so mistakes would be common.

## Consequences

- A library sorted into folders works without any metadata.
- Two runs of a US comic marked `Volume` 1 and 2 end up in one series with repeated numbers. The user has to split them.
- Two different series with the same title and kind are joined. The user has to split them.
- A chapter with both `Number` and `Volume` loses the information about its volume. We can add it when there is a place for it.
- `AlternateSeries` and story arcs aren't read yet.
