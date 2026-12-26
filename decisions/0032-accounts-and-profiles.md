# ADR-0032: Accounts and profiles

- Status: Accepted
- Date: 2026-12-26

## Context

Household members and friends share one server. Some share a tablet or TV, and a child doesn't need a login. Progress, ratings and trackers must not mix. Changing who owns progress later would be costly, so the decision is needed before the first migration.

## Decision

- An **account** is for signing in. It has a login, password, role and devices.
- A **profile** is a person who reads. An account has one or more profiles. The first is created with the account.
- Progress, shelf, trackers and annotations belong to the **profile**, not the account.
- With one profile, the app doesn't ask who is reading.
- A profile can have a PIN. The server checks it, with limited attempts.
- A token belongs to an account. It can be permanently assigned to a profile, for example for Mihon. The app sends the profile in the `X-Profile-Id` header, and the server checks that it belongs to the account.

## Options considered

- Accounts only: a simpler model, but switching people on a shared device means signing out.
- Profiles without accounts: no protection when the server is reachable from the internet.

## Consequences

- One more level in the database and API, visible in the interface only with a second profile.
- A PIN protects from a household member and doesn't replace a password. Someone whose data should be truly private should have a separate account.
- Deleting a profile deletes its progress, so it needs confirmation.
- OIDC sign-in will be a separate ADR.
