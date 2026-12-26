# ADR-0043: Backups

- Status: Proposed
- Date: 2026-12-26

## Context

Need 11. User files can be scanned again, but progress and manual corrections can't.

## Decision

- The server backs up the database without stopping, on a schedule, and keeps a set number of copies.
- Every copy is verified by opening it and checking its integrity.
- A copy doesn't contain the key from ADR-0029. The interface says so plainly.
- An additional copy is made before every migration.

## Options considered

- Users copying the database file: risks a corrupted copy of a live database.

## Consequences

- Restoring is done with a command while the server is stopped.
- A copy on the same disk doesn't protect against that disk failing.
