# ADR-0006: SQLite with SQLx

- Status: Accepted
- Date: 2026-12-26

## Context

A typical installation is one container, from one to a dozen or so users, and a library of up to hundreds of thousands of files.

## Decision

SQLite in WAL mode is the only database. We access it through SQLx, with migrations in the repository and queries checked at compile time. Writes go through a single connection.

## Options considered

- PostgreSQL: better concurrency, but a second container and harder backups.
- Both databases: twice the testing, and queries limited to what they share.
- An ORM (SeaORM, Diesel): less SQL, more abstraction.

## Consequences

- Installation needs no configuration, and the whole database is one file.
- Backups use the SQLite mechanism, not a plain copy of a live database.
- The database file must not be kept on a network share.
- The scanner writes in short transactions so that it doesn't block progress updates.
