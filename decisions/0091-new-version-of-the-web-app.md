# ADR-0091: A new version of the web app

- Status: Accepted
- Date: 2026-12-29

## Context

The web app comes from the server (ADR-0084), so an update of the server also updates the app. ADR-0088 therefore gave it no update screen. But a page that stays open keeps the old version. This is most visible in the installed app, which has no button to reload and can wait in the background for days. An old app can also misunderstand a newer server, because the API can change until version 1.0.

## Decision

- The web app asks its own server whether its main file changed. It compares the `ETag` from the start of the app with the current one. The request has no body and goes to no other server.
- It asks when someone comes back to the app, at most once in 15 minutes.
- When the file changed, the library and the settings show "There is a new version" with a "Refresh" button. The button loads the page again at the same address.
- The reader never shows it, and nothing reloads by itself.
- When the server doesn't answer or sends no `ETag`, the app says nothing.
- This adds to ADR-0088. The rest of it stays.

## Options considered

- **Comparing the version number of the server:** simple, but it doesn't change between builds of the same version, and the old app doesn't know which version its own files are from.
- **A service worker:** can download the new version in advance, but it keeps its own copy of the files, which is a common reason for a stale app.
- **Reloading by itself:** no button, but it would interrupt whatever someone is doing.
- **Only a mark in the settings, as on Android:** quieter, but there the old app keeps working, and here it may not fit the server any more.

## Consequences

- A proxy that removes the `ETag` turns the message off. Closing and opening the app still gets the new version, because the server tells the browser to check every file each time.
- A proxy that changes the `ETag` on every request would show the message all the time. We come back to this if it happens to someone.
