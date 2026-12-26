# ADR-0025: Editions and trackers in scope

- Status: Accepted
- Date: 2026-12-26

## Context

In existing solutions, the owner misses support for editions (such as "1st edition") and native support for trackers, such as MangaBaka for manga.

## Decision

- Editions are part of the model from the first migration.
- Trackers are built into the server. They need no plugin or external script.

## Options considered

- Edition as a tag or a note in the title: it can't be filtered reliably or linked to an ISBN.
- Trackers in the mobile app: progress from other clients wouldn't reach the tracker.

## Consequences

- Details are in ADR-0026 (editions) and in ADR-0027, 0028 and 0029 (trackers).
