# ADR-0042: Detecting file changes

- Status: Accepted
- Date: 2026-12-26

## Context

Need 8. System notifications about files don't work reliably on network shares.

## Decision

- We watch folders, and a change starts a scan of that folder only.
- We take a file only when its size has stopped changing.
- A periodic scan always runs, once a day by default. A network share can have a more frequent one.

## Options considered

- Watching only: misses changes on SMB and NFS.
- Periodic scan only: reliable, but delayed.

## Consequences

- Large libraries on Linux may need a higher inotify limit. The server shows this as a warning.
