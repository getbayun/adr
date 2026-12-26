# ADR-0038: Podcast and magazine model

- Status: Accepted
- Date: 2026-12-26

## Context

A magazine is a series of dated issues. A podcast is a series of episodes that exist before a file does and that the server downloads itself.

## Decision

- **Magazine:** the title is a series, an issue is a work, and the issue date is the edition's `published`. The format is PDF, EPUB or CBZ.
- **Podcast:** the show is a series, an episode is a work, and the recording is an `audio` rendition. An episode without a downloaded file has no rendition.
- The feed address and episode data from the feed are in separate tables (stage 10). A feed belongs to a library, which determines access to episodes without a file.
- A library has a mode: `external` (read-only) or `managed` (the server downloads and deletes files by set rules). `managed` is allowed only for podcasts and only in a folder that the server created.

## Options considered

- Separate episode tables with their own progress: simpler feeds, but a second shelf, a second history and a second player.
- A magazine as an ordinary ebook: loses sorting by issue date.

## Consequences

- Progress, shelf and history work unchanged.
- The rule that user files are read-only stays. The only exception is files that the server downloaded.
- Downloading from addresses supplied by users needs protection against access to the local network (SSRF).
