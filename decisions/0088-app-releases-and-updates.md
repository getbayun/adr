# ADR-0088: Releases and updates of the app

- Status: Accepted
- Date: 2026-12-28

## Context

The app gets onto a phone only with a cable today, and it has the debug key. It should update itself, first on Android, later in the way that each system allows. ADR-0057 requires that checking for updates is optional and sends no data about the installation.

The app comes from GitHub and the server from its owner, so the app can be newer than the server. The API can change until server version 1.0.

## Decision

**Releases**

- The server and the app have one version and one release in the `bayun` repository. A tag such as `v0.2.0` starts a workflow that runs all checks, builds and signs the APK and prepares a draft of a release. The project owner publishes it. A release that is out is never changed.
- The workflow stops when the tag and the version of the app differ, or when the version code doesn't grow.
- Publishing the Docker image is a separate decision. Until then a release has only the app.

**The key**

- The project owner creates one key, only for this app, and keeps it by the rules of ADR-0079: in the secrets of a GitHub environment that waits for the owner's approval each time, with a copy outside GitHub. Signing is a separate job, away from Gradle and its plugins.

**What the app reads**

- `https://getbayun.com/app/index.json` never changes its address. It only says where the description of the latest release is.
- That description, `app.json`, is a file of the release: the version, the version code, the list of changes, the oldest server that fits, and the address, size and SHA-256 of the APK for each processor type.
- The server tells its version to a connected device. When it is too old, the app doesn't offer the update and says that the server comes first. Without a connected server the app can update.

**On Android**

- The app checks at most once a day, when it starts, and when a person asks. Settings show the version, the changes and a switch that turns the daily check off. The check sends no version, device or server.
- A new version is only a mark in the settings. Nothing is downloaded or installed until the person chooses it, and nothing interrupts reading.
- The app downloads with `background_downloader` (ADR-0080), compares the size and SHA-256, and gives the file to Android's `PackageInstaller`. Android refuses an APK with another key or a lower version code.
- The app asks for an update without a question, which Android can allow from version 12. It always handles the case when Android asks.
- For now the app isn't registered with Google, and the owner opens no account there. When Google's verification of developers reaches files downloaded directly, a person has to allow unregistered apps in the phone once. The app and the instructions for installing it explain how. When Android refuses an update for this reason, the app says so instead of showing a general error.
- The installer is a small Kotlin plugin of our own in `packages/`. Only `data` uses it (ADR-0081).

**Other systems**

- The screen in the settings is shared. Only the way to install differs, and each gets its own ADR before its first release.
- iOS doesn't let an app install itself. The first candidate is a source for AltStore Classic and SideStore with files from the same release.
- The candidate for Windows is the Microsoft Store, and for Linux our own Flatpak repository.
- The web app comes from the server (ADR-0084) and has no update screen.

## Options considered

- **The package `ota_update`:** ready and popular, but version 7.1.0 adds permissions that we don't need, such as access to storage, and doesn't ask Android for an update without a question.
- **Asking GitHub's API for the latest release:** no file of our own, but it limits requests from one address and ties installed apps to GitHub.
- **The APK from the person's own server:** always fits the server, but the image grows and iOS gains nothing.
- **Separate versions of the server and the app:** a small fix of the app wouldn't touch the server, but people would have to know which pairs fit.
- **Downloading in the background:** fewer steps, but it uses data and battery without being asked. It can come later as a choice.
- **A separate channel for tests:** every 0.x release is a test. We come back to this before 1.0.
- **Registering the app with Google now:** no unlocking for anyone, but the owner would give Google personal data before the app has users.
- **Only Google Play:** no code of our own, but it needs an account and a review of each version. If the app goes there, it needs a build without its own installer.

## Consequences

- An app with the debug key has to be removed once, and the device connected again. When the new key is lost, everyone has to do the same.
- GitHub sees the address of a person who checks for updates, as with the Mihon extension (ADR-0079).
- **Google's verification of developers will make installing harder.** From January 2027 it spreads to all countries and, over several months, to all sources of apps. There is no date yet for files downloaded directly. To allow unregistered apps, a person turns on developer mode, restarts the phone, waits 24 hours and confirms. They can allow it for seven days or without a limit. After seven days updates stop again, so the instructions recommend no limit. ADB works without any of this.
- We come back to registering before the first public release. A free account covers up to 50 devices, and a full one costs 25 USD and needs an identity document.
- To check on a phone and a tablet: an update from one release to the next, whether the system asks, no network, a broken download, another key, a server that is too old, a phone that doesn't allow unregistered apps, and that the connection and settings stay.
- Sources, read on 2026-12-28: [conditions for an update without a question](https://github.com/aosp-mirror/platform_frameworks_base/blob/master/core/java/android/content/pm/PackageInstaller.java), [verification in 2027](https://developer.android.com/blog/posts/android-developer-verification-2027), [its FAQ](https://developer.android.com/developer-verification/guides/faq), [steps to allow unregistered apps](https://ppc.land/google-wants-a-name-behind-every-android-app-by-march-2027/), [AltStore sources](https://faq.altstore.io/developers/make-a-source).
