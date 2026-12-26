# ADR-0001: ADRs in a separate repository

- Status: Accepted
- Date: 2026-12-26

## Context

The project covers a server, an app and a plugin, and decisions affect all of them. The owner wants an ADR for every decision, kept outside the code repository.

## Decision

All ADRs live in the `bayun-adr` repository. Code refers to them by number.

## Options considered

- A `docs/adr` folder in the code repository: one PR for code and decision, but decisions shared by several repositories have no natural home.

## Consequences

- One source of decisions for all repositories.
- A decision and its code are two separate PRs, so the PR template in the code repository must ask for an ADR number.
