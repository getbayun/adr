# ADR-0041: Reading history

- Status: Accepted
- Date: 2026-12-26

## Context

Needs 14 and 29. `progress` keeps only the latest state, and the past can't be reconstructed.

## Decision

- From stage 2 we record a **reading run** (`reading_run`), one pass through a rendition from start to finish, and **sessions** (`reading_session`) with time and range.
- Rereading is a new run. The previous one stays.
- The client sends sessions with its own identifier, so a retry after losing the network doesn't create a duplicate.
- A profile can turn history off and delete it. An administrator doesn't see other people's history.
- The statistics screen comes in stage 5.

## Options considered

- Recording every page turn: exact, but large and too detailed for privacy.
- Only together with statistics: earlier data would be lost.

## Consequences

- Reading time is approximate, because a phone doesn't know whether anyone is looking. The client cuts long breaks.
- Mihon probably won't report sessions.
