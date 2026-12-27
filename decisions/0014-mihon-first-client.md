# ADR-0014: Mihon as the first client

- Status: Accepted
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

2026-12-27. We checked it in the documentation, the changelog and the public extension library of Mihon ([tachiyomix](https://github.com/mihonapp/tachiyomix), 1.6.0 and the unfinished 1.7). We didn't read the code of the trackers in Mihon, because they are written for similar servers (ADR-0034). We didn't try it on a device, because the library has nothing to try.

**An extension alone can't send progress.** Mihon asks it for lists, details, chapters, pages and images. It never tells it that something was read, and there is no way to give Mihon the progress from the server.

**A tracker inside Mihon would send little.** According to the documentation, it updates after the last page of a chapter or when a chapter is marked as read. It wouldn't send the page, and rereading couldn't be recognised (ADR-0077). Mihon has such trackers for three self-hosted servers, and they are part of the app.

**JPEG XL works** since Mihon 0.17.0 according to its changelog. We still check one such comic on a device.

What follows:

- The extension is only for reading. We test progress through the API, and our own app in stage 4 brings it to readers.
- We don't ask the authors of Mihon for a tracker now, because nobody can install Bayun yet. We come back to it after the first public release. This replaces the last point of the findings above.

Ways around it that we rejected:

- Guessing from the pages that Mihon downloads: it also loads pages ahead and downloads whole chapters, so the history would have readings that never happened, and it can't be repaired later.
- Reading the database of Mihon from the extension: it isn't part of the library, could break with any update and would reach everything that the person reads.
- Pretending to be one of the servers that Mihon has a tracker for: against the clean room, and it would tie our API to someone else's.
