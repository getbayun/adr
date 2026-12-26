# ADR-0034: The clean room covers every similar project

- Status: Accepted
- Date: 2026-12-26

## Context

ADR-0002 names specific projects. BookOrbit (AGPL-3.0), which the owner pointed to as a source of ideas, has joined them, and more may appear.

## Decision

- The rules of ADR-0002 cover every server or app with a similar purpose, whatever its license.
- Public websites, user documentation, demos and your own installation may be used.
- Reading code or descriptions of its implementation is not allowed, including automatic repository summaries (such as DeepWiki).
- We write an idea down as a need, in our own words, in `IDEAS.md`, and its source in `PROVENANCE.md`.

## Options considered

- Adding projects to a list: easy to miss one.

## Consequences

- Complements ADR-0002, doesn't replace it.
- Libraries we use as dependencies fall under ADR-0016, and their code may be read.
