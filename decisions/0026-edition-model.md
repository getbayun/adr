# ADR-0026: Model of editions and publication lines

- Status: Accepted
- Date: 2026-12-26

## Context

"Edition" means two different things:

1. A successive edition of the same book: "1st edition", "2nd revised edition".
2. A line in which a whole series is published: regular, Deluxe, omnibus. Deluxe volume 1 can contain volumes 1–3 of the regular line.

Trackers count progress in the base numbering, so the second case also affects synchronization.

## Decision

- An edition has a `statement` (text from the book, such as "2nd revised edition") and an optional `edition_number` for sorting and filtering.
- A **publication line** (`series_line`) belongs to a series. An edition can point to a line and its number in it.
- A collected volume is a separate work in the same series, without a base number.
- **Coverage** (`edition_coverage`) says which volumes or chapters of the base numbering an edition contains, for example Deluxe 1 is volumes 1–3.
- After a collected volume is finished, the volumes it covers show the state "read in Deluxe 1" in the library and don't return as next to read. The state is computed from coverage for each profile. The volumes' own progress and history stay empty.
- Fields corrected by hand go to `locked_fields`. The scanner and online metadata don't overwrite them.
- The edition date belongs to the edition, and the date of first publication (`first_published`) to the work.
- Missing edition information stays empty. We don't assume it is the first edition.

## Options considered

- A text field only: doesn't solve the numbering of Deluxe volumes and omnibuses.
- A separate series for each line: simple, but splits the series in the catalogue and in the tracker.
- A collected volume as an edition of several works at once: more exact, but complicates every query.

## Consequences

- Users can filter by edition, keep several editions side by side and have progress in each.
- Files rarely state the edition. The scanner reads it from metadata or the name only sometimes, so manual editing, also in bulk, is necessary.
- We don't distinguish reprints within one edition.
