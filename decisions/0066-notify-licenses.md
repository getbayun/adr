# ADR-0066: CC0-1.0 and BSL-1.0 for folder watching

- Status: Accepted
- Date: 2026-12-26

## Context

ADR-0042 needs notifications from the system about changed files. The server targets Linux first, but nothing should block other systems later. The `notify` crate covers Linux, macOS and Windows with one interface. Its license is CC0-1.0, and one of its dependencies, `xxhash-rust`, uses BSL-1.0. ADR-0016 allows neither without a separate decision.

## Decision

We use `notify`. In `deny.toml` we allow CC0-1.0 only for `notify` and BSL-1.0 only for `xxhash-rust`, not for every dependency.

Both licenses are permissive and compatible with AGPL-3.0. CC0-1.0 gives up the author's rights as far as the law allows. BSL-1.0 is similar to MIT.

## Options considered

- The `inotify` crate (ISC): needs no new license, but works only on Linux, so every other system would need its own code.
- Only the periodic scan: no dependency, but ADR-0042 asks for watching.
- Allowing both licenses for every dependency: less to maintain, but CC0-1.0 says plainly that it gives no patent license, so each such dependency deserves a look.

## Consequences

- One piece of code watches folders on every system.
- CC0-1.0 gives no patent license. For a library that passes on file notifications this risk is small.
- Another dependency with one of these licenses needs a new exception.
