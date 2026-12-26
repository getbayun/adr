# ADR-0045: Online metadata

- Status: Proposed
- Date: 2026-12-26

## Context

Needs 13 and 20. Sources differ in license and quality, and users don't want to lose their own corrections.

## Decision

- Each source is a separate adapter and a separate ADR with its license and limits.
- For each field the administrator sets the order of sources and a rule: fill if empty, overwrite or leave alone.
- Fields in `locked_fields` are never overwritten.
- We record where a field's value came from.
- Fetching is off by default, because it sends titles outside.

## Options considered

- One source: simpler, but none covers manga, books and audiobooks.

## Consequences

- We don't distribute data under an NC license (such as MangaBaka's) with the project. The user's installation fetches it (ADR-0057).
