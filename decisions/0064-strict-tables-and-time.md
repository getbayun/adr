# ADR-0064: Strict tables and time in milliseconds

- Status: Accepted
- Date: 2026-12-26

## Context

By default SQLite accepts any value in any column, for example text in a number column. It also has no type for time. Both choices apply to every table, and changing them later means rebuilding the tables or converting the data. So they are needed before the first migration is released.

## Decision

- Every table is `STRICT`. SQLite then rejects a value of the wrong type.
- A moment is an `INTEGER` with Unix time in milliseconds, UTC. This covers the columns ending in `_at` and `missing_since`.
- `mtime_ns` stays in nanoseconds, because it is only compared with what the file system reports (ADR-0008).
- Dates of publication stay text, because a book may state only the year.

## Options considered

- Ordinary tables with checks only in the code: a bug or a manual fix in the database could store a wrong type unnoticed.
- Seconds: enough for people, but two progress updates in the same second couldn't be ordered (ADR-0009).
- ISO 8601 text: readable in the database, but longer, and it sorts correctly only when every value is written the same way.

## Consequences

- Only the types `INTEGER`, `REAL`, `TEXT`, `BLOB` and `ANY` are available. Yes/no values are `INTEGER`.
- Reading the database by hand needs a conversion, such as `datetime(updated_at / 1000, 'unixepoch')`.
- Tools that open the database file need SQLite 3.37 or later.
