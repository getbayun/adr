# ADR-0050: Age limits

- Status: Proposed
- Date: 2026-12-26

## Context

Need 16, as an addition to library access from ADR-0033.

## Decision

- A work can have a minimum age, and a profile a maximum allowed rating.
- By default, a profile with a limit doesn't see unrated works. This can be changed.
- The server checks the limit, just like library access.
- When an account has a profile with a limit, the app suggests a PIN for profiles without one.

## Options considered

- Hiding in the app only: easy to bypass.

## Consequences

- Most files have no ratings, so a separate children's library remains the simpler way.
