# ADR-0081: Layout of the app's code

- Status: Accepted
- Date: 2026-12-28

## Context

ADR-0062 requires code that is readable and testable. Someone who didn't write the app should find the code of a screen at once and test it without a server.

## Decision

```text
apps/client/
  lib/
    main.dart        starts the app
    routes.dart      addresses of screens, only text
    app/             connects addresses with screens, main navigation, theme choice
    features/        one folder for each part a person sees
      library/       library_screen.dart, library_controller.dart, widgets
      series/
      reader/
      connect/
      settings/
    shared/          parts of screens that several features use, such as the choice of an edition
    data/            repositories: catalogue, progress, session, downloads
    l10n/            texts, English and Polish
  test/              the same folders as lib
    fakes/           repositories for tests
  e2e/               browser, axe and NVDA
packages/
  design/            theme, focus ring, cover, components (ADR-0035)
  m3e/               expressive components ported from Compose (ADR-0082)
  api_client/        generated from openapi.json
```

**Three layers, in one direction:** screen, controller, repository.

- A **screen** only shows state and passes on what a person did.
- A **controller** (a Riverpod notifier) holds the state of one screen and its rules. It knows nothing about widgets.
- A **repository** is the only code that talks to the server, the database or the device. Offline reading changes repositories, not screens.

**Rules that a test checks by reading the imports:**

- A feature doesn't import another feature or `app`. It opens another screen by its address from `routes.dart`.
- What several features show together goes to `shared`, which imports only `data` and `packages/design`. A component without the app's data goes to `packages/design`.
- Only `data` calls the API client. Screens and controllers may use its types, because the API is ours and copying every type would add code without value.
- `packages/design` knows nothing about the API or the app's data. It gets plain values.
- `data` doesn't import `features`, `shared` or `app`.

**Tests:**

| What | How |
|---|---|
| Controller | without widgets, with fake repositories |
| Screen | a widget test with fake repositories, including names for screen readers, 48 dp targets and 200% text |
| Repository | with a fake HTTP client, and the database in memory |
| Components | in `packages/design`, in both themes, including contrast |
| The whole app | in a browser against a real server with generated comics: keyboard, axe and NVDA |

Time comes from `clock`, so a test can set it. Fakes are ordinary classes, not a mocking package.

## Options considered

- **Folders by type** (`screens`, `controllers`, `widgets`): simple at first, but one change touches the whole tree.
- **A package for each feature:** the strongest borders, but a lot of configuration for one developer. The test of imports gives most of that.
- **A separate layer of use cases:** Flutter's guide advises it only when needed. We add one when two controllers share a rule.
- **An interface for every repository:** in Dart a fake can implement an ordinary class, so it would only double the files.

## Consequences

- A new part of the app is a new folder, and deleting the folder removes it.
- A change of a type in `openapi.json` can reach a screen. The compiler shows where.
- The structure follows Flutter's [guide](https://docs.flutter.dev/app-architecture/guide) and [example](https://docs.flutter.dev/app-architecture/case-study), with controllers in place of view models.
