# ADR-0039: Collections, reading lists and relations

- Status: Proposed
- Date: 2026-12-26

## Context

Needs 1, 2 and 3: grouping series, reading in a set order and showing what connects to what.

## Decision

- A **collection** is a set of series or works without an order.
- A **reading list** is an ordered sequence of works, also from different series.
- Both belong to a profile and can be shared on the server. A viewer sees only items from their libraries, without information about hidden ones.
- A **relation** connects two series: sequel, side story, alternative version, adaptation, other. We compute the opposite direction.

## Options considered

- One table for collections and lists: fewer tables, but unclear ordering rules.
- Relations between works as well: a possible extension.

## Consequences

- A shared world for many series is a universe from ADR-0059, not a relation or a collection.
- Editions aren't a relation. ADR-0026 covers them.
- Importing CBL lists comes in stage 9.
