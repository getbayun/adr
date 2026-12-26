# ADR-0016: Dependency licenses

- Status: Accepted
- Date: 2026-12-26

## Context

A clean room makes no sense if an unwanted license enters through a dependency.

## Decision

- No questions asked: MIT, Apache-2.0, BSD, ISC, Zlib, Unicode.
- MPL-2.0 and LGPL: after a separate ADR.
- GPL-3.0 and AGPL-3.0: in the server after a separate ADR, forbidden in the app.
- Non-standard licenses and `GPL-2.0-only`: forbidden.
- `cargo-deny` checks Rust in CI. Dart and Kotlin packages have a separate check.
- FFmpeg and UnRAR need their own ADRs.

## Options considered

- A manual check before release: finds problems too late.

## Consequences

- The rules follow from ADR-0018: AGPL-3.0 for the server, MPL-2.0 for the app.
- Some libraries will be ruled out, especially on the app side.
