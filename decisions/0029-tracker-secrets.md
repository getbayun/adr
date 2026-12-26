# ADR-0029: Storing tracker tokens

- Status: Proposed
- Date: 2026-12-26

## Context

A tracker token has to be read to be used, so a hash alone (as in ADR-0012) isn't enough. A copy of the database shouldn't expose people's accounts.

## Decision

- We encrypt tokens in the database with an AEAD algorithm (XChaCha20-Poly1305).
- The key is outside the database: in a file or an environment variable. On first start, the server creates a key file that only it can access.
- The API never returns a stored token, not even to the administrator. Logs mask it.
- Disconnecting a tracker deletes its token right away.

## Options considered

- Plain text: a leaked database copy means leaked accounts.
- A key derived from the user's password: safer, but background sync wouldn't work after a restart.

## Consequences

- Protects a copy of the database, but not against someone who has taken over the server.
- After restoring a backup without the key, trackers have to be connected again.
