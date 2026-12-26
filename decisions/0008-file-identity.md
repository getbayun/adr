# ADR-0008: File identity

- Status: Accepted
- Date: 2026-12-26

## Context

Users move files, rename them and fix metadata inside archives, which changes the hash. Publishers also release corrected files of the same edition, often under a different name. None of these may erase progress or reading history.

## Decision

Progress belongs to the rendition (ADR-0007), not to the file. The scanner matches a file in this order:

1. Same path, size and modification time: nothing changed, the archive isn't opened.
2. Same path, different content: same rendition, metadata and hash need a refresh.
3. New path and the BLAKE3 hash of a file marked as missing: the file was moved.
4. New path and new content, but the same publication: a **replaced file**, same rendition. This happens automatically only when all of these match:
   - the library and format,
   - the identifier in the file (EPUB publication identifier, ISBN) and the title,
   - exactly one file of this publication is marked as missing.
5. A similar but uncertain file (such as only the same title and number, or the old file still exists): a new file and a **suggestion** for the administrator, "Is this a new version of file X?". Once confirmed, progress, history and annotations move to one rendition.
6. Otherwise: a new file.

**History doesn't disappear on its own.** Neither the scanner nor removing a file or library deletes progress, history or annotations. The database blocks deleting a rendition that has them. Such a rendition is hidden in the catalogue but stays in the profile's history. Only its owner, or deleting the profile, removes history.

**Position after a replacement.** EPUB looks up the text fragment (ADR-0009). CBZ, PDF and audio return to the same page or second, at most to the end of the file. A completed item stays completed.

A missing file gets `missing_since` and isn't deleted. When a library's root folder is unavailable or unexpectedly empty, the scan stops.

## Options considered

- Path only: loses progress after a move.
- Hash only: loses progress after a metadata edit.

## Consequences

- A full hash requires reading the whole file, so we compute it in the background.
- A changed and moved file without an identifier (typical for CBZ) needs one confirmation.
- It must be possible to undo a wrong automatic match, so the server records what it matched.
- A new edition usually has a different identifier, so it won't replace the old one.
- A copy of an existing file doesn't take over its rendition automatically.
