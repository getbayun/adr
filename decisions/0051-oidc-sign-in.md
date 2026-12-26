# ADR-0051: OIDC sign-in

- Status: Proposed
- Date: 2026-12-26

## Context

Need 17: one sign-in for many home services.

## Decision

- OIDC (Authorization Code with PKCE) is an option next to a password.
- We link an account by the provider's stable identifier, not by email address.
- New accounts from OIDC are created only when the administrator turns this on, and they have no access to any library.
- One administrator account with a password always remains.

## Options considered

- Trusting proxy headers: simple, but a configuration error gives full access.

## Consequences

- After sign-in the usual tokens from ADR-0012 apply, so clients don't change.
