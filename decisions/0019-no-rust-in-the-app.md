# ADR-0019: No Rust in the app at first

- Status: Proposed
- Date: 2026-12-26

## Context

`flutter_rust_bridge` makes it possible to use Rust code in a Flutter app, for example to read archives offline.

## Decision

At first the app is pure Dart and talks to the server over REST. We add Rust to the app only if a measurement shows the need.

## Options considered

- `flutter_rust_bridge` from the start: shared logic, but a more complex build for every platform.

## Consequences

- Simpler builds and debugging.
- Offline CBZ support is written separately in Dart.
- We come back to this if the offline reader is too slow.
