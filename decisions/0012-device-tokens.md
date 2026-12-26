# ADR-0012: Device tokens

- Status: Accepted
- Date: 2026-12-26

## Context

Clients are the app, the extension and e-readers. It must be possible to disconnect a lost phone without changing the password.

## Decision

Each device gets a random token sent in the `Authorization: Bearer` header. The database stores only its hash. We hash passwords with Argon2id. A token belongs to an account and can be assigned to one profile (ADR-0032). A token never appears in a URL or in logs.

**Connecting a device with one link.** The app creates a link such as `https://home.example.org/connect#K7QP-2M9X` that can be pasted or scanned as a QR code. The code after `#` isn't sent to the server in the address. The extension separates it and exchanges it for a token. The code works once, for 10 minutes, with limited attempts, and the database stores only its hash. The person creating the link chooses the profile and device name.

**OPDS (stage 9).** An e-reader signs in with HTTP Basic, using a separate device token as the password.

## Options considered

- A permanent key in a copied address: the most convenient, but it stays in the clipboard and logs, and anyone who sees it has access until it is revoked.
- JWT: no database read, but hard to revoke.
- Cookie sessions: good in a browser, awkward in an extension.
- OIDC: useful later, unnecessary in the MVP.

## Consequences

- Connecting Mihon means pasting one link, without giving the extension a password.
- OPDS readers without HTTP Basic support won't work. If that turns out to be a problem, an ADR in stage 9 will settle it.
- One device can be revoked immediately.
- Every request reads the database, which is negligible with SQLite.
- A separate ADR in stage 4 will decide how the browser stores the token.
