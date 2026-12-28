# ADR-0080: What the app is built from

- Status: Accepted
- Date: 2026-12-28

## Context

The app needs state management, addresses for screens, an API client and a local database. Every package is one more thing to update and check, and it has to work on Android and the web, later also on other systems.

## Decision

| Need | Choice |
|---|---|
| State | `flutter_riverpod` |
| Addresses of screens | `go_router` |
| Components | `material_ui` (ADR-0035) |
| Texts in many languages | `intl` and Flutter's own generator |
| Secrets and settings | `flutter_secure_storage`, `shared_preferences` |
| Covers on the device | `cached_network_image` |
| Local database | `drift` |
| Downloads | `background_downloader` |
| Lint rules | `very_good_analysis`, `riverpod_lint` |

- A package enters with the first code that uses it, not earlier. Before writing our own code we check whether Dart, Flutter or a package we already have does the job.
- **The API client is generated** from `openapi.json`. A trial on our real file chooses between `swagger_parser` and `openapi_generator`: the one whose code compiles and keeps the types wins. CI fails when the generated code doesn't match `openapi.json`.
- **Licenses.** The rules of ADR-0016 stay. This ADR adds two permissions for the app:
  - OFL-1.1, only for fonts bundled with the app.
  - `dbus` and `nm`, both MPL-2.0. They come with `connectivity_plus` and `wakelock_plus` for Linux. The app has the same license (ADR-0018).
- CI checks the licenses of all packages, including indirect ones.

## Options considered

- **Bloc:** mature and explicit, but more code for every screen.
- **Only what Flutter has:** no dependency, but with many screens it turns into a library of our own.
- **`sqflite`:** well known, but it needs a second package outside phones, and mistakes in queries appear only when they run.
- **A client written by hand:** full control, but 76 schemas to keep in step with the server.
- **Finding the server in the home network by itself:** a server in Docker usually can't announce itself without changes to its network, and a browser can't search at all. An address or a link from ADR-0012 is enough for now, and we can come back to this after stage 4.

## Consequences

- pub.dev doesn't mark `flutter_riverpod` as ready for the web, because it depends on Flutter's test package. A trial app with version 3.5.0 still builds and runs in a browser.
- On 2026-12-28 all these packages were installed together with Flutter 3.50.4, and the trial app was built for the web and Android. This shows that the versions fit, not that each package does its job.
- Riverpod and drift generate or need code that a newcomer has to learn.
- An app built for Android SDK 37 has to ask for access to the local network before it reaches a server at home. Flutter 3.50 still builds for SDK 36, where no question is needed. We deal with it when Flutter moves.
- Sources: <https://pub.dev>, <https://developer.android.com/privacy-and-security/local-network-permission>
