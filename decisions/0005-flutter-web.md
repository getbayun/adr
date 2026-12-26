# ADR-0005: Web app in Flutter Web

- Status: Proposed
- Date: 2026-12-26

## Context

The web app sits behind a login, so SEO doesn't matter. Flutter Web draws on a canvas, because its HTML renderer was removed. Accessibility is a requirement (ADR-0063), and Flutter Web exposes content to screen readers through a separate layer that is off by default.

## Decision

We build the web app from the same code as the mobile app. We don't use Jaspr. The semantics layer is turned on at startup for everyone.

Before stage 4 we build a small trial: a catalogue screen and the comic reader, tested with a screen reader, with a keyboard only and at 200% text size. If the trial fails ADR-0063, we don't use Flutter Web.

## Options considered

- Jaspr: real HTML, but every view has to be written twice.
- Nuxt, Next.js or SvelteKit: the best web app and accessibility, and a third ecosystem in the project.

## Consequences

- One interface codebase.
- Slower first load and weaker text selection.
- The always-on semantics layer costs some performance. The trial measures it.
- An EPUB reader in the browser requires embedding an HTML element.
