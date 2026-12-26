# ADR-0062: Clear, readable and testable code

- Status: Accepted
- Date: 2026-12-26

## Context

The owner requires code that is clear, readable and testable. One person develops the project with the help of AI, so the code has to be easy to check for someone who didn't write it.

## Decision

**Readability**

- Simple code beats clever code. Names come from the data model: work, edition, rendition, file.
- A function does one thing. A comment explains why, not what.
- Every public type and function in `domain` and `api` has documentation.
- `unsafe` is forbidden, except in the crate that talks to PDFium.
- Production code doesn't use `unwrap` or `expect` on data from outside. Errors have types and context.

**Testability**

- Rules live in `domain`, without I/O. Time, randomness, files and the network are passed in from outside, so a test can replace them.
- Tests check behaviour, not private details.
- We test storage on a real SQLite database, and the API through HTTP against `openapi.json`.
- Parsers and positions also get property tests and malformed files.
- Every bug fix comes with a test that fails without it.
- Test files are generated or in the public domain. We don't commit anyone's books or comics.

**CI blocks a merge** when formatting, `clippy`, `flutter analyze`, tests or the license check fail. Warnings count as errors.

## Options considered

- A required coverage percentage: easy to measure, but encourages tests without value. We report coverage and don't set a threshold.
- Rules without CI: they fade under time pressure.

## Consequences

- Features take longer at first, and changes are safer later.
- A PR that is hard to understand goes back for simplification, even if it works.
