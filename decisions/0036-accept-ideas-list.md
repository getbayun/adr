# ADR-0036: Accepting the list of ideas

- Status: Accepted
- Date: 2026-12-26

## Context

`IDEAS.md` contains 31 needs collected from the public pages of similar projects.

## Decision

- The owner accepted all of section 2 of `IDEAS.md`. Numbers and stages are in that table and in `HANDOFF.md`.
- Items that need an architecture choice have their own ADRs (0039–0053). The others are features: 5, 6, 10, 12, 15, 24, 25, 26, 27 and 30.
- The chapter editor (10) saves to the database, and the duplicates list (12) deletes nothing.
- Podcasts and magazines also join the plan (ADR-0037).

## Options considered

- Choosing a few items: a smaller scope, but the owner wants everything.

## Consequences

- The scope roughly doubles, so the order of stages matters more than the list.
- The MVP grows only by reading history, folder watching, duplicates and backups.
- The order within a stage can change without a new ADR. Removing an item needs one.
