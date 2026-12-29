# ADR-0092: Full screen in a browser

- Status: Proposed
- Date: 2026-12-29

## Context

On Android the reader hides the bars of the system together with its menu. In a browser the address bar stays and takes space from the page. An app installed from the browser has no address bar, but it still shows the bars of the system.

A browser goes to full screen only after a tap or a key, and it can leave it at any time, for example with Escape. Safari on an iPhone allows it only for video.

## Decision

- In a browser the menu of the reader has a button that turns full screen on and off.
- The settings of the screen (ADR-0044) get one more: always full screen, off by default. The reader then goes to full screen with the first tap or key. When someone leaves full screen, it stays off until the next comic.
- Closing the reader ends full screen.
- The button and the setting exist only where the browser says that it allows full screen. On Android the app keeps doing what it does now.
- This adds to ADR-0044 and ADR-0090. The rest of them stays.

## Options considered

- **Full screen for the whole app:** more space also in the library, but it hides the address, the tabs and the clock where nobody asked for it.
- **Full screen each time the menu hides:** the same as on Android, but browsers show their own message each time, and the page changes its size.
- **Only the installed app:** no code, but not everyone wants to install it.

## Consequences

- The first Escape leaves full screen, because the browser takes that key. The second one does what the reader says.
- On an iPhone the only way is to install the app.
- Sources, read on 2026-12-29: [requestFullscreen](https://developer.mozilla.org/en-US/docs/Web/API/Element/requestFullscreen), [the request for the iPhone in WebKit](https://bugs.webkit.org/show_bug.cgi?id=206854).
