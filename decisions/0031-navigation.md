# ADR-0031: Navigation and layout on different screens

- Status: Proposed
- Date: 2026-12-26

## Context

One Flutter codebase serves phone, tablet and web (ADR-0005).

## Decision

- Four main places: Library, Shelf, Downloads, Settings.
- Phone: `NavigationBar` at the bottom, edition choice in a bottom sheet.
- Wide screen: `NavigationRail` on the left, edition choice in a side panel.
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
- We set the layout breakpoint in stage 4.
