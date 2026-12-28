# ADR-0084: Connecting with a link or a QR code

- Status: Proposed
- Date: 2026-12-28

## Context

ADR-0012 describes a link with a one-time code. Someone has to create it, and the app has to receive it. A home server can have any address, so Android can't recognise its links as belonging to our app.

## Decision

**Creating.** Settings get the screen "Connect a device". It asks for a name and, with more than one profile, for the profile. It shows a QR code, the link with a button to copy it, and the time that is left. We draw the QR code ourselves from the package `qr` (BSD-3-Clause).

**Receiving.** The QR code holds the same ordinary link. The phone's own camera reads it and opens it in the browser, on a page of the Bayun server. That page offers two buttons: connect this browser, or open the Bayun app. The second passes the address and the code to the app through `bayun://connect`. The app also accepts a pasted link.

- Nothing is exchanged without a tap. The app first shows the address of the server, because the code works only once, and a link can come from a stranger.
- The app removes the code from the address right after reading it, so it doesn't stay in the history.
- On an `http` address the app says that the connection isn't encrypted and lets the person continue.

## Options considered

- **A scanner in the app with `mobile_scanner`:** the most popular one, but on Android it uses Google's ML Kit. That isn't open source, and it reports its use to Google. ADR-0016 rules it out.
- **A scanner with `flutter_zxing`** (MIT): open, but it brings the camera, its permission and code in C++. We can add it if the phone's camera turns out to be awkward.
- **Verified Android links:** need a list of addresses known when the app is built.

## Consequences

- The app needs no access to the camera.
- One more tap than with a scanner in the app.
- The link works only with a server that also serves the web app (ADR-0083). Otherwise the person pastes it.
- Another app on the phone could claim `bayun://` and take the code. The code works once and for 10 minutes, and the person sees which app opens.
- Source: <https://developers.google.com/ml-kit/terms>
