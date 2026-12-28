# ADR-0005: Web app in Flutter Web

- Status: Accepted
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

## Trial result

2026-12-28, Flutter 3.50.4 and `material_ui` 1.14.0. The trial had a catalogue of 1000 made-up series and a comic reader. The conditions were written down before it, in [issue 60](https://github.com/getbayun/bayun/issues/60). All of them were met.

| Condition | Result |
|---|---|
| Screen reader | An automatic test with NVDA in Chromium finds a series, opens a volume, turns a page and goes back. Names, roles, states, the number of results and the page are read out. |
| Keyboard only | The same path works, focus is visible, and it returns to its place after the dialog and the reader close. |
| Text at 200% | Nothing overlaps or gets lost, also at the width of a phone and with browser zoom. |
| Fields and scrolling | No letters were lost, and clicks after scrolling reached the right series. axe finds no errors. |
| Speed on a tablet | The covers were loaded after 1.4 to 1.7 seconds, and scrolling ran at 58 frames per second, where the browser allows 60. The semantics layer made no visible difference. |

Limits of the trial: NVDA was driven by a script, nobody who uses a screen reader every day tried it, the tablet loaded the app over USB, and scrolling had a steady speed.

What the app has to do itself, because Flutter doesn't:

- one clear outline for the focused control, because the tint from Material is too faint
- autofill turned off for fields that don't need it, because otherwise Flutter leaves a field without a name in the page, and NVDA reads it
- touch targets of 48 dp turned on for the web
- titles in the top bar that wrap with large text

The test with NVDA runs on GitHub, so the app can have one from the start. Flutter has open bugs with focus, typing and scrolling when the semantics layer is on, so each new version of Flutter goes through this test. If a bug blocks a main path and we can't work around it, we come back to this decision.
