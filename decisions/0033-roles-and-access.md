# ADR-0033: Roles and library access

- Status: Accepted
- Date: 2026-12-26

## Context

Not everyone should see everything, especially a child. Selected people should handle scanning and correcting data.

## Decision

- Two account roles: **administrator** (libraries, accounts, correcting data) and **reader**.
- Library access is granted to a profile. No entry means no access.
- A profile can get only the libraries available to its account. The administrator sets the account's scope, and the account owner sets the profile's scope.
- An administrator manages all libraries, but their reading profiles also have their own scope.
- The server checks access in every request, including thumbnails and files. Unavailable content returns 404, not 403, so as not to reveal that it exists.
- There is no open registration. The administrator creates an account, and the invited person sets the password through a one-time link.

## Options considered

- Permissions for individual works: precise, but tedious to maintain.
- Age ratings: useful, but metadata rarely has them. A possible extension.

## Consequences

- The simplest way to handle children's content is a separate library.
- A work with files in two libraries shows only the renditions available to the profile.
- The last administrator can't be deleted or demoted.
