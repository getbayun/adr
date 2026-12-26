# ADR-0014: Mihon as the first client

- Status: Proposed
- Date: 2026-12-26

## Context

Our own app arrives only in stage 4. The owner already knows Mihon extensions.

## Decision

The first client is a Mihon extension in its own repository, written from scratch. Work starts with a technical trial of progress synchronization.

## Options considered

- Flutter right away: full control, but longer without a working reader.
- OPDS: many clients at once, but limited synchronization.

## Consequences

- A real client tests the API early.
- Android only.
- **Unconfirmed:** progress synchronization may require a tracker inside the Mihon app itself, and so the consent of its authors. In that case the extension is only for reading, and we test progress through the API.

## Findings from documentation, 2026-12-26

- The Kavita extension for Mihon uses the API. It uses the OPDS address only for convenient setup.
- Mihon describes synchronization for self-hosted servers as "Enhanced services" and lists three: Komga, Kavita and Suwayomi. This suggests that support is built into the app, but the documentation doesn't say whether an extension can add its own.
- According to the Kavita documentation, progress in Mihon syncs per chapter, not per page.
- For the trial: if an extension isn't enough, we ask the Mihon authors to add Bayun to that list.

## Trial result

[to be filled in at the start of stage 3]
