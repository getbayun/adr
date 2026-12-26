# ADR-0021: Content kind separate from format

- Status: Accepted
- Date: 2026-12-26

## Context

A PDF can be a book, a comic or a magazine. An EPUB can be a fixed-layout manga. So the file format doesn't say what the content is.

## Decision

Kind and format are two independent fields at different levels of the model:

- **`kind`** on the edition (comic, ebook, audiobook, magazine, podcast) decides the place in the catalogue and the default reader settings.
- **`format`** on the rendition (`cbz`, `epub`, `pdf`, `audio`) decides the reader, the position and how files are downloaded.

A library has a `default_kind`, used when the kind doesn't follow from the format. The user can change an edition's kind.

The API also returns a list of capabilities (`pages`, `file`). The client checks capabilities instead of guessing from the format.

## Options considered

- One field: a PDF comic would end up among books.
- Guessing the kind from content: unreliable. It might serve as a hint one day.

## Consequences

- Changing the kind doesn't affect progress or files.
- The list of formats has no `CHECK` constraint in the database, because changing one in SQLite means rebuilding the table. The domain code guards it.
