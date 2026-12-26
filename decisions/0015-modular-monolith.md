# ADR-0015: Modular monolith

- Status: Accepted
- Date: 2026-12-26

## Context

Private individuals install the server, and one person develops it.

## Decision

One process and one Docker image. The code is split into crates: `domain`, `storage`, `scanner`, `formats`, `api`, `server`. `domain` doesn't depend on the others. The exception is a child process for PDFium (ADR-0022). The job queue runs in the process and keeps its state in SQLite.

## Options considered

- Microservices or a separate worker: independent scaling that nobody needs here.
- A single crate: simpler, but with slower compilation and weaker boundaries.

## Consequences

- Simple installation and updates.
- A process crash stops everything, so a scan must be resumable.
