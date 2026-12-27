# ADR-0063: Accessibility is a requirement

- Status: Accepted
- Date: 2026-12-26

## Context

The owner decided that accessibility is a requirement, not an extra. Reading and listening matter especially to people who use screen readers, large text or a keyboard. Adding accessibility later costs more than designing with it.

## Decision

The app and website meet **WCAG 2.2 level AA**. A feature that doesn't isn't finished.

- **Screen reader:** every control has a name, role and state. Progress, editions and errors are available as text.
- **Keyboard:** everything works without a mouse or touch, with visible focus and a logical order. The reader and player have keyboard shortcuts.
- **Text:** the interface works at 200% text size without losing content.
- **Contrast:** at least 4.5:1 for text, 3:1 for large text and for meaningful graphics.
- **Colour** is never the only carrier of information.
- **Touch targets** are at least 48×48 dp. Every gesture has a button that does the same.
- **Motion** respects the system setting.
- **Web:** the Flutter semantics layer is on for everyone from startup, because it is off by default.
- **Website:** plain semantic HTML that works without JavaScript.

**Testing**

- Widget tests check labels, touch target sizes and contrast in CI.
- Before a stage closes, we go through its main paths with TalkBack and, on the web, NVDA, and with a keyboard only.
- The app has no releases for iOS and macOS at first. Before the first one, we go through the same paths with VoiceOver.
- An accessibility bug that blocks a main path blocks a release.

## Options considered

- Best effort without a standard: nothing to check against.
- Level AAA: some criteria can't be met for all content. We apply single ones where it is easy, such as higher contrast in the EPUB reader.
- An audit before 1.0 only: problems in the architecture would surface too late.

## Consequences

- ADR-0005 depends on this: if the Flutter Web trial fails, the web app will use HTML.
- The EPUB engine (ADR-0024) must pass the same requirements.
- We can't describe the pictures in comics. The app states the volume, page and progress and keeps all controls accessible. The limitation is described in the documentation.
- The website should publish an accessibility statement with known gaps.
