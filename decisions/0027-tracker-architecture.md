# ADR-0027: Tracker architecture

- Status: Proposed
- Date: 2026-12-26

## Context

Trackers differ in sign-in, rating scale and unit of progress: chapter, volume, page or percentage. They are sometimes unavailable and have rate limits. A faulty sync can destroy a user's history.

## Decision

**Our own state is the source of truth.** The server has a shelf for each profile: status, rating 0–100, dates, number of rereads. It also works without a tracker.

**Adapters.** Each tracker is a separate module behind a shared interface. It declares how to sign in, its units of progress and its rating scale.

**Links.** We link manga at series level and books at work level. Automatic matching needs a reliable identifier. A similar title alone gives only a suggestion to confirm.

**Sending.**

- By default it works one way: from the server to the tracker. The user starts an import from the tracker.
- Before writing, the adapter reads the remote state. Automation never moves progress back and never deletes entries.
- We send the highest completed volume or chapter in the base numbering, taking into account the coverage from ADR-0026. We don't guess an unknown conversion of volumes to chapters.
- Changes go to a queue in SQLite. Successive changes to the same item are merged, and failures are retried less and less often, respecting `Retry-After`.

**Privacy.** A tracker is turned on separately for each profile. A series can be excluded from syncing.

## Options considered

- Full two-way sync: convenient, but conflicts risk data loss. Possible later.
- Sending right away in the request that saves progress: a tracker outage would block reading.
- A plugin system from the start: too much work before the second adapter.

## Consequences

- A tracker outage doesn't affect reading.
- Manually moving progress back in the tracker needs action from the user.
- A tracker gets only what the server knows. A client that doesn't save progress on the server won't sync anything.
