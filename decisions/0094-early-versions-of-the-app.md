# ADR-0094: Early versions of the app

- Status: Proposed
- Date: 2026-12-29

## Context

A change reaches a phone only with the next release (ADR-0088). Someone who wants to test it earlier needs a cable again, or an APK with another key. ADR-0088 left a channel for tests for later. Now there is a need for it.

Early versions should come out by themselves. Today the key waits for the owner's approval each time, so automatic versions need another way to it. Two more things limit us: Android never installs an older version over a newer one, and the address that always leads to the latest release on GitHub skips early versions.

## Decision

**When an early version comes out**

- After each merge to `main` that changes the app and passes all checks, a workflow builds, signs and publishes an early version as a pre-release on GitHub. When several changes come together, only the last one gets a version.
- A stable version works as before: a tag, the owner's approval, a draft, and the owner publishes it.

**Versions**

- An early version is called `0.1.2-dev.7`. The first part is the next stable version, and the last number is the count of changes in `main` since the previous stable one, so numbers can be missing. It comes before `0.1.2`.
- The workflow computes the version code from the number of commits in `main`: twice that number for an early version, and one more for a stable one. It grows with every change, so `0.1.2` installs over every `0.1.2-dev`. The number in `pubspec.yaml` no longer counts.
- All releases come from `main`. A later one has everything from the earlier ones, whichever channel it is in.
- The list of changes in an early version is the titles of the changes since the last stable version, newest first and at most 20. They are only in English. A stable version keeps its list in both languages.

**The key**

- Both channels need the same key, because otherwise Android wouldn't install one over the other. It gets a second place: a GitHub environment `early`, without approval, which only `main` can use. The environment `release` stays as it is.
- `main` changes only through a pull request that passes the checks. That merge now takes the place of the approval.
- The signing job takes its script from the repository and only the packages from the build. Until now the script came together with the packages, so a harmful Gradle plugin could have replaced it. This changes for stable versions too.

**What the app reads**

- `https://getbayun.com/app/index.json` gets a second address, for the early channel. Apps that don't know it keep reading the first one.
- There the workflow puts a copy of `app.json` of the newest release, early or stable. It lives on GitHub Pages of the `bayun` repository and changes without a commit.

**In the app**

- "Updates" in the settings get a switch, "Early versions", off by default. It says that they come often, can have errors, may need a newer server, and that the way back is only the next stable version.
- Turning the switch on or off checks for updates at once. The rest is the same: the mark, one check a day, nothing installs without a press, and the requests say nothing about the person.
- When someone turns it off with an early version installed, that version stays, and the app says so. The next stable version replaces it. Going back at once means removing the app and connecting the device again.
- Both channels are the same app with the same data. A newer version has to read what an older one saved. It never has to work the other way round.
- When the server is too old, the app doesn't offer the update, as before. A change that needs a newer server also raises the version in `main`.

This adds to ADR-0088. The rest of it stays.

## Options considered

- **The owner approves each early version:** the key would stay behind one door, but someone has to press a button after every change, and the owner wants early versions to be automatic.
- **An early version only when someone asks for it:** fewer versions, but the app would again be behind the web app on a test server.
- **Another key for early versions, with Android's key rotation:** the stable key would never leave its place. But Android 8 and older don't know rotation, and going back to the stable key needs a special permission in the signature. That is much to get wrong with a key that can't be replaced.
- **A second app next to the stable one, with its own key:** the safest for the key, and a broken early version wouldn't touch the stable one. But it isn't a switch in the settings: the device has to be connected twice, and settings and later also downloads would exist twice.
- **GitHub's API with the list of releases:** no file of our own, but it limits requests from one address (ADR-0088).
- **A file on a branch of the repository:** no Pages, but a commit after every release.
- **Changing `index.json` in every release:** no second place, but the workflow would need a key to another repository.

## Consequences

- **The approval no longer protects the key itself.** Someone who gets a harmful change into `main` can sign an app with it, or read the key. Before, they also needed the owner's approval of the signing. What remains is the review before a merge. An app on the stable channel still gets only what the owner publishes.
- When the key leaks, there is no way to replace it without removing the app from every device. We come back to the second app, or to key rotation, before 1.0 or when someone else can merge.
- The owner adds the key and its password to the environment `early` once.
- The channel starts with the first stable version that has the switch. Older apps don't see early versions.
- When an early version can't start, it can't update itself either, and has to be replaced by hand with an APK from GitHub.
- The list of releases on GitHub fills with early versions. We delete none for now.
- A server built from `main` says only the next stable version. When a server is also from between two releases, its owner has to update it together with the app.
- To check on a phone and a tablet: turning the switch on, stable to early, early to early, early to stable, turning it off with an early version, and that the connection and settings stay.
- Sources, read on 2026-12-29: [the latest release skips pre-releases](https://docs.github.com/en/rest/releases/releases), [Pages from a workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).
