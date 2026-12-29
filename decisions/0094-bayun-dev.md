# ADR-0094: Bayun Dev, a second app with early versions

- Status: Proposed
- Date: 2026-12-29

## Context

A change reaches a phone only with the next release (ADR-0088). Someone who wants to test it earlier needs a cable again. ADR-0088 left a channel for tests for later. Now there is a need for it, and early versions should come out by themselves, without a press of the owner.

An automatic version has to be signed without the owner's approval. If it had the key of the stable app, that key would lose its protection. With another key, Android doesn't install one app over the other.

## Decision

**Two apps**

- Bayun Dev is a second Android app from the same code, a flavor of the build. It has its own identifier `com.getbayun.app.dev`, its own name and an icon that looks different. It installs next to Bayun.
- Each has its own key. The key of the stable app stays only behind the owner's approval.
- Someone connects each app to the server separately, and settings on the device are separate too. Reading progress is on the server, so both show the same.
- A link that connects a device (ADR-0085) works with both. When both are installed, Android asks which one should open it.
- Each app updates itself in the same way, with the same screen, and only from its own releases. The installed app decides which ones, so there is no switch.
- "Updates" in the stable app get a link to Bayun Dev, with a note that early versions come often and can have errors.

**Releases of Bayun Dev**

- They live in their own repository, `getbayun/bayun-dev`. It has only a workflow and instructions, no code of the app.
- Every hour the workflow looks at `main` in `bayun`. When the app changed there since the last early version, and all checks passed, it builds, signs and publishes the newest state. It can also be started by hand.
- A version is called `0.1.2-dev.7`. The first part is the version in `main`, or the next one when that is already released. The last number is the count of changes since the last stable version, so numbers can be missing. The version code is the number of commits in `main`.
- The list of changes has the titles of the changes since the last stable version, newest first and at most 20. They are only in English.
- `https://getbayun.com/app/dev.json` never changes its address and leads to the latest release in that repository, just as `index.json` does for the stable app.

**Keys and signing**

- The owner makes the second key like the first one and keeps a copy outside GitHub. It is in an environment of `bayun-dev` that only its `main` can use and that asks nobody.
- The signing job takes its script from the repository and only the packages from the build. Until now the script came together with the packages, so a harmful Gradle plugin could have replaced it. This changes for stable releases too.

This adds to ADR-0088. The rest of it stays.

## Options considered

- **One app with a switch between channels:** nothing to connect twice, but both channels need the same key, and automatic signing would leave the stable key without the owner's approval. Android's key rotation would allow two keys, but Android 8 and older don't know it. After switching back, the early version would stay until the next stable one.
- **Early versions among the releases of `bayun`:** no second repository, but they would hide the stable ones in the list and in notifications. The address of the latest release skips pre-releases, so we would need another place that always leads to the newest one. The key would lie in the repository with the code.
- **A signal from `bayun` after each merge instead of a look every hour:** faster, but it needs a token that can write to another repository and has to be renewed.
- **The owner approves each early version:** safer for the key, but someone has to press a button after every change.

## Consequences

- When the key of Bayun Dev leaks, the stable app is safe. Then Bayun Dev gets a new key, and people install it again.
- When an early version doesn't start, the stable one still works. Bayun Dev then has to be replaced by hand with an APK from GitHub.
- A harmful change merged into `main` reaches people with Bayun Dev within about an hour. The review before a merge is the only barrier there.
- A new version comes up to about an hour after a merge, plus the time of the checks and the build. GitHub can delay scheduled workflows, and turns them off after 60 days without activity in the repository.
- An early version can need a server that has no release yet. Then the app says that the server comes first. A server built from `main` doesn't tell its exact state, so whoever runs one updates it together with Bayun Dev.
- Bayun Dev isn't registered with Google either, so the limits from ADR-0088 count for it too.
- To check on a phone and a tablet: both apps next to each other, a link that connects a device with both installed, an update of Bayun Dev, and that the stable app never offers an early version.
- Sources, read on 2026-12-29: [the latest release skips pre-releases](https://docs.github.com/en/rest/releases/releases), [scheduled workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows).
