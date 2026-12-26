# ADR-0046: Review queue for new files

- Status: Proposed
- Date: 2026-12-26

## Context

Need 19: new files should wait until their data is checked.

## Decision

- The queue is a state in the database. Files stay where they are.
- It is turned on separately for each library and is off by default.
- Only the administrator sees waiting items. They can be approved in bulk.

## Options considered

- A separate folder from which the server moves files: breaks the read-only rule.

## Consequences

- Files that are already visible don't return to the queue after a rescan.
