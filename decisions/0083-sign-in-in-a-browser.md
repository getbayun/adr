# ADR-0083: Signing in in a browser

- Status: Proposed
- Date: 2026-12-28

## Context

ADR-0012 gives every device a token and leaves open how a browser keeps it. A phone has encrypted storage for secrets, a browser doesn't. A home server often uses plain HTTP and shares its address with other services on other ports.

## Decision

**A cookie, only for the web app.** The token is the same as in ADR-0012, and only the way of keeping it differs. The Android app keeps its token in `flutter_secure_storage` and sends it as before.

- The web app asks for a cookie when it signs in with a password or a code. The server then sends the token only in the cookie, and `token` in the answer is `null`. No script sees the token.
- The cookie is `HttpOnly`, `SameSite=Strict` and has `Path=/api`. It is also `Secure` when the `Origin` of the request starts with `https`.
- It lasts 400 days, the longest that Chrome allows. The server renews it when the app starts and asks for its account.
- Disconnecting the browser's own device also deletes the cookie.
- When a request has both `Authorization` and a cookie, only `Authorization` counts.

**Requests from other pages.** With a cookie alone, every request other than `GET` and `HEAD` also needs the header `X-Bayun-App: 1`. Another page can't add it, because the browser first asks the server for permission (CORS), and our server never gives it.

## Options considered

- **`localStorage`:** no change in the server, and every port has its own. But any script that gets into the page can copy the token and use it anywhere until the device is disconnected.
- **Memory only:** the safest, but a refresh of the page signs the person out.
- **Encrypted storage of `flutter_secure_storage` on the web:** the key lies next to the data, so a script can read both.
- **Only `SameSite=Strict` against other pages:** not enough. In a trial, a page on another port of the same address sent a `POST` together with the cookie.
- **Comparing `Origin` with `Host`:** breaks behind a proxy that changes `Host`.

## Consequences

- A script injected into the page can still act as the person while the page is open, but can't take the token away. ADR-0084 makes injecting harder.
- Browsers don't separate cookies by port. Another service on the same address gets the cookie when someone opens its page under `/api`. The documentation has to recommend a separate name for the server, such as `bayun.example.org`.
- Without HTTPS the cookie travels unencrypted, just like the token does today (ADR-0072).
- Checked on 2026-12-28 in Chrome: the limit of 400 days, cookies between ports, and that a request with an extra header is stopped by the browser.
- Source: <https://www.ietf.org/archive/id/draft-ietf-httpbis-rfc6265bis-18.html>
