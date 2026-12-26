# ADR-0003: Server in Rust with Axum

- Status: Accepted
- Date: 2026-12-26

## Context

The server often runs on a NAS or a small VPS. It scans archives, computes hashes, scales images and streams audio.

## Decision

We write the server in Rust. Axum on Tokio handles HTTP.

## Options considered

- PHP/Symfony: a faster start, but a weaker fit for long background jobs and a single executable.
- Go: simple and light, but the owner chose Rust.

## Consequences

- Low memory use and good concurrency.
- Longer compile times and a learning curve: ownership, borrowing, async.
- CPU-heavy work must not block Tokio threads. It goes to a separate pool.
