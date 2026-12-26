# ADR-0007: Data model

- Status: Accepted
- Date: 2026-12-26

## Context

A book can have several editions, each in several formats. Manga is published in different lines (such as regular and Deluxe) with different volume numbering. A book may have no series or belong to several. An audiobook can be one file or many. The model should cover all of this from the first migration, although the MVP supports only CBZ.

## Decision

Hierarchy: **work → edition → rendition → file**.

- A **work** is a book, volume or issue. It is the main object in the catalogue.
- An **edition** is an edition in the publishing sense: "1st edition", "2nd revised edition", a translation, or an audiobook with a given narrator. It has a kind, publisher, language, year and ISBN. See ADR-0026 for details.
- A **rendition** is an edition in one format, with one position space. The EPUB and PDF of the same edition are two renditions of one edition. Progress belongs to the rendition.
- A **file** is an ordered part of a rendition. Only files belong to a library. Everything else is shared across the server.
- A **series** is optional. A work can belong to many series, and its number is a property of that relation.
- A **universe** from ADR-0059 connects series of different kinds (books, audiobooks, comics, magazines).
- Removing a file or library doesn't remove the rendition, progress or history (ADR-0008).
- Pages, EPUB layout and similar technical data are in `manifest_json`.
- The **table of contents** uses one table for all formats. It arrives in stage 6 together with authors and identifiers.

## Options considered

- Separate models for each kind: simpler at first, but without shared progress.
- The file as the main object: can't handle multiple files or multiple editions.
- Edition equal to format: the EPUB and PDF of the same edition would duplicate publishing data, and "1st edition" would have no object of its own.
- Series and works tied to a library: an ebook and audiobook from different libraries would never meet.

## Consequences

- PDF, EPUB and audio can be added without rebuilding the main tables.
- There is one more level. The interface hides the choice when there is only one edition or rendition.
- The scanner doesn't merge works of different kinds automatically, because a manga and a novel often share a title. It suggests a merge and the user decides.
- Works and editions need manual merging and splitting.
- A work without a file available to the user is invisible.
