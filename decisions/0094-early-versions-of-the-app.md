# ADR-0094: Early versions of the app

- Status: Proposed
- Date: 2026-12-29

## Context

A change reaches a phone only with the next release (ADR-0088). Someone who wants to test it earlier needs a cable again, or an APK with another key. ADR-0088 left a channel for tests for later. Now there is a need for it.

Two things limit us. Android never installs an older version over a newer one. And the address that always leads to the latest release on GitHub skips early versions.

## Decision

**Versions**

- An early version is called `0.1.2-dev.1`, then `0.1.2-dev.2`. It comes before `0.1.2`. The server and the app still share one version.
- The version code grows with every release, early or stable, and is never used twice. So `0.1.2` installs over `0.1.2-dev.2`.
- All releases come from `main`. A later one therefore has everything from the earlier ones, whichever channel it is in.
- The list of changes in an early version says what is new since the last release of any kind. In a stable one it says what is new since the last stable one.

**Releases**

- An early version goes through the same workflow: all checks, the same key and the same approval by the project owner. Without the same key Android wouldn't install one channel over the other.
- After the owner approves the signing, the workflow publishes it as a pre-release by itself. A stable version stays a draft that the owner publishes.
- An early version comes out when the owner asks for it, not after every change.

**What the app reads**

- `https://getbayun.com/app/index.json` gets a second address, for the early channel. Apps that don't know it keep reading the first one.
- There the workflow puts a copy of `app.json` of the newest release, early or stable. It lives on GitHub Pages of the `bayun` repository and changes when a release comes out, without a commit.

**In the app**

- "Updates" in the settings get a switch, "Early versions", off by default. It says that they can have errors, may need a newer server, and that the way back is only the next stable version.
- Turning the switch on or off checks for updates at once. Nothing else changes: the same mark, the same daily check, nothing installs without a press, and the requests still say nothing about the person.
- When someone turns it off with an early version installed, that version stays, and the app says so. The next stable version replaces it. Going back at once means removing the app and connecting the device again.
- The oldest server that fits can be an early version too. Then `0.1.2-dev.1` is older than `0.1.2-dev.2`. When the server is too old, the app doesn't offer the update, as before.
- Both channels are the same app with the same data. A newer version has to read what an older one saved. It never has to work the other way round.

This adds to ADR-0088. The rest of it stays.

## Options considered

- **A second app next to the stable one:** a broken early version wouldn't touch the stable one, and going back would be easy. But the device has to be connected twice, and settings and later also downloads would exist twice. It can still come later.
- **An early version after every change in `main`:** the fastest way to test, but each one waits for the owner's approval, and the app would show a new version several times a day.
- **Signing early versions without approval:** no click at all, but then anyone who can push a tag could sign an app that installs over the stable one.
- **GitHub's API with the list of releases:** no file of our own, but it limits requests from one address (ADR-0088).
- **A file on a branch of the repository:** no Pages, but a commit after every release, and GitHub doesn't offer raw files as hosting.
- **Changing `index.json` in every release:** no second place, but the workflow would need a key to another repository.
- **Dates as versions:** no question which number comes next, but nobody sees which stable version it leads to.

## Consequences

- The channel starts with the first stable version that has the switch. Older apps don't see early versions.
- People on the early channel find errors first. When an early version can't start, it can't update itself either, and has to be replaced by hand with an APK from GitHub.
- An early version can need a server that has no release yet. Then only people who build the server from `main` can use it, until the Docker image comes out.
- The project owner approves more releases, each with one press.
- To check on a phone and a tablet: turning the switch on, stable to early, early to early, early to stable, turning it off with an early version, and that the connection and settings stay.
- Sources, read on 2026-12-29: [the latest release skips pre-releases](https://docs.github.com/en/rest/releases/releases), [Pages from a workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages), [events of the workflow's own token](https://docs.github.com/en/actions/concepts/security/github_token).
