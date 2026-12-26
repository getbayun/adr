# ADR-0009: Progress position

- Status: Accepted
- Date: 2026-12-26

## Context

A page, a place in an EPUB and a second of a recording are different quantities. EPUB has no fixed pages: font, line spacing, margins and screen size change how text is split. A percentage alone is too imprecise to return to a place.

## Decision

A position is a type with variants, stored as JSON. The **format** decides the variant, not the kind of content:

| Format | Position |
|---|---|
| CBZ, PDF | `{"type":"page","index":12}` (from 0) |
| EPUB | `{"type":"locator","href":"text/ch3.xhtml","progression":0.42,"text":{"before":"…","after":"…"}}` |
| audio | `{"type":"time","ms":734000}`, from the start of the whole rendition |

**EPUB: we store a place in the text, not on the screen.** The position is the first character visible on the screen.

- `href` is the chapter file.
- `progression` (0–1) is the number of that character divided by the number of characters in the chapter. We never compute it from scroll height or screen number.
- `text` holds about 40 characters before the place and 40 after it. It is required wherever the chapter has text.
- `cfi` is optional.

We count characters after normalization: Unicode NFC, runs of whitespace as one space, soft hyphens removed. The rule is the same for the server and the app, with shared test cases.

Returning to a place:

1. Check whether the `text` fragment is at `progression`.
2. If not, find the nearest occurrence in the chapter, then in the whole book.
3. If there is none, use `progression`, and finally `fraction`.

Opening a book or changing the font doesn't save a new position. Only moving forward or back does. Otherwise the place would drift back a little with every change.

Next to the position we store `fraction` (0–1 of the whole rendition). It drives the progress indicator and serves as a fallback position when the file has changed.

The later event time wins a conflict. The server rejects times in the future.

## Options considered

- Percentage only: simple and imprecise.
- Page number in EPUB: different on every device.
- CFI only: precise, but not every engine supports it.
- Separate tables: strict types, but three synchronization paths.

## Consequences

- One progress endpoint for all formats.
- Changing the font or line spacing doesn't move the position. Only the split into screens differs, so the fragment may end up in the middle of the screen.
- The same mechanism finds the place after a file is replaced with a corrected one (ADR-0008).
- Changing a PDF's kind from ebook to comic doesn't break progress.
- The application checks that the JSON is valid and the variant matches the format, not the database.
- A device with a wrong clock can override newer progress.
