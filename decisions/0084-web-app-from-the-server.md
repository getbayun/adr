# ADR-0084: The web app comes from the server

- Status: Accepted
- Date: 2026-12-28

## Context

The web app needs an address. When it is the same as the address of the API, a cookie works (ADR-0083) and the browser needs no permissions between addresses. ADR-0012 also puts a code after `#` in a link, and the app now uses `#` for its screens.

## Decision

- The server serves the web app from the folder in a new setting, `BAYUN_WEB_DIR`. Without it the server has only the API, as today.
- The Docker image contains the web app and sets that folder. One more stage of the `Dockerfile` builds it with the official Flutter archive, checked by its SHA-256. `docker build .` stays the only command.
- Screens have ordinary addresses, such as `/settings`. For an address that is neither a file nor under `/api`, the server sends the start page. An unknown address under `/api` is still a problem in JSON, and a missing file is still a 404.
- The browser checks on every start whether the files changed, because their names don't. So the app is always as new as the server.
- The server adds a security policy (CSP): scripts, styles, fonts and requests only from the same address, and no other page can put the app in a frame. Our only script inside the page moves to a file.
- The web app always talks to the server it came from and doesn't ask for an address.

## Options considered

- **One public web app for all servers:** a page on HTTPS can't connect to a home server on HTTP, and whoever runs that page could reach everyone's tokens.
- **A separate container with the web app:** one more part to run and keep in the same version.
- **Files inside the server's program:** one file to run, but every build of the server would need Flutter first.

## Consequences

- The image grows by the size of the web app, and building it takes longer.
- The version of Flutter is in one more place. The check that watches Flutter's version covers it too.
- Flutter downloads fonts for letters we don't bundle, such as Japanese, from Google. The policy stops that, so they show as boxes until we serve these fonts ourselves. That comes before step 4 shows titles.
- An app built from our code on Windows talks to a local server through the proxy of Flutter's development server.
- Checked on 2026-12-28 in Chrome: the current web app starts under this policy.
