# ADR-0024: EPUB engine in the app

- Status: Open
- Date: 2026-12-26

## Context

Flutter has no built-in EPUB reader. The choice affects reading quality, not the data model, because the position from ADR-0009 doesn't depend on the engine.

## Decision

[to be made after a trial at the start of stage 8]

## Options considered

- **Readium through native code:** mature on Android and iOS, but the web needs a separate solution.
- **A WebView with a JavaScript reader:** one engine on all platforms, harder gestures and performance.
- **Our own rendering in Flutter:** full control and by far the most work.

## Trial criteria

- Returning to the same place after a font change and on another device.
- Polish hyphenation, footnotes, tables, right-to-left text.
- Smoothness on a weaker phone and offline operation.
- **Required:** accessibility according to ADR-0063, including a screen reader and large text. An engine that fails is out.
- A license allowed by ADR-0016.

## Consequences

- Stages 0–7 don't depend on this decision.
