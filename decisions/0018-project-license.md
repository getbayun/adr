# ADR-0018: Project license

- Status: Accepted
- Date: 2026-12-26

## Context

The clean room gives us a free choice. The license must be settled before we publish code and accept the first outside PR.

## Decision

- Server: **AGPL-3.0** (`AGPL-3.0-only`).
- App, API client and `packages/design`: **MPL-2.0**.
- The name and logo aren't covered by the code licenses (ADR-0056).

AGPL makes sure that modified versions offered over a network stay open. MPL makes it easier to publish the app in the App Store. We chose the `only` variant because it can be widened to `or-later` in the future, but not the other way round.

## Options considered

- **MIT or Apache-2.0:** the most freedom for others, also in closed products. Apache adds a patent clause.
- **AGPL-3.0:** whoever offers a modified version over a network must share its code. Some companies avoid it.
- **Closed source:** ruled out by ADR-0057.
- **A license that forbids commercial use:** matches the intent, but isn't an open source license, so it makes contributions and an F-Droid listing harder.

## Consequences

- A later change needs the consent of contributors unless they sign a CLA first.
- Server code must not be moved to the app without its authors' consent, because it has a different license.
- App and server dependencies follow different rules (ADR-0016).
- This is not legal advice.
