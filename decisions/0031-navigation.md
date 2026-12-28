# ADR-0031: Navigation and layout on different screens

- Status: Accepted
- Date: 2026-12-28

## Context

One Flutter codebase serves phone, tablet and web (ADR-0005).

## Decision

- Four main places: Library, Shelf, Downloads, Settings. A place appears when it works: Downloads with offline reading in stage 4, Shelf in stage 5.
- Every screen has its own address. The browser's back button, a refresh and a shared link lead to the same place.
- Phone: a navigation bar at the bottom, edition choice in a bottom sheet.
- The breakpoint is a window width of 600 dp, where Material ends the compact size. We measure the window, not the device, so a split screen and a resized browser work the same way.
- Wide screen: a navigation rail on the left, edition choice in a side panel.
- ADR-0035 says which bar and rail we use.
- Readers and the player use the full screen, without the main navigation.
- A work with one edition and one format opens without asking for a choice.
- Kind filters are hidden while the library has only one kind.
- Server administration is visible only to the administrator.

## Options considered

- Separate tabs for comics, ebooks and audiobooks: they split the editions of the same work.
- A side menu on the phone: hides the main places.

## Consequences

- Comics, books and audiobooks are in one catalogue, and filters separate them.
- The web has no downloads into the app, so "Downloads" is hidden there.
- At 200% text size the bar at the bottom grows instead of cutting its labels.
