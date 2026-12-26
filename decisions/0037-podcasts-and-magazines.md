# ADR-0037: Podcasts and magazines in the model, support later

- Status: Accepted
- Date: 2026-12-26

## Context

The owner wants the model to account for them, but their support can wait.

## Decision

- The `podcast` and `magazine` kinds are in the model from the first migration.
- The stage 0 model test covers both kinds.
- The scanner, screens and episode downloads come in stage 10.

## Options considered

- Leaving them out: a simpler model, but adding a kind later in SQLite means rebuilding tables with a `CHECK` constraint.

## Consequences

- Until stage 10 the API doesn't allow creating a library of these kinds.
- Details are in ADR-0038.
