# ADR-0035: Theme based on Material 3 Expressive

- Status: Accepted
- Date: 2026-12-28

## Context

The owner proposed going straight to Material 3 Expressive (M3E). State checked on 2026-12-26: Material is a separate `material_ui` package from the Flutter team and gets M3E in stages. The changelog up to version 1.11.0 lists a style variant, `IconButton`, `ElevatedButton`, morphing shapes and motion springs. The Material Design site still says that M3E isn't available in Flutter, and only community packages offer full sets.

## Decision

- We design in M3E from the start: large corner radii, grouped lists, buttons that change shape when pressed, spring-based motion.
- We use `material_ui`, not `package:flutter/material.dart`.
- What `material_ui` lacks comes from `packages/design`. Screens take it only from there, so switching to an official component later doesn't touch the screens.
- For a component we look in this order: an expressive one in `material_ui`, a single widget from the community package `material_3_expressive`, our own port in `packages/m3e` (ADR-0082), the plain one in `material_ui`. The theme always comes from `material_ui`.
- A widget from `material_3_expressive` is wrapped in `packages/design`, and no other package may import it. Before we use it, it has to pass the same checks as our own: keyboard, screen reader, 200% text and both themes. If it fails, we take the next option.
- The navigation bar and rail are the first case: the bar is the plain one from `material_ui`, and the rail is our own.
- M3E is the base, and the bookshelf from ADR-0030 is the identity. The colours are ours. Colours from the Android wallpaper can be an option, never the default.
- Decorative motion turns off when the system asks for reduced motion. Readers have no decorative animations.

## Options considered

- Plain M3 and a later change: safer, but the design would have to be done twice.
- A community package as the foundation: complete right away, but the whole look depends on a small project.
- A separate look on iOS: the most native, twice the work.

## Consequences

- We will write a few components ourselves and throw them away one day.
- The app on an iPhone will look like Material.
- State on 2026-12-28, `material_ui` 1.14.0: M3E covers the common buttons, icon buttons, the floating button, the loading indicator, typography, shapes and springs. The navigation bar and rail are still the plain ones, and there are no button groups or expressive toolbars.
- `material_3_expressive` 1.2.5 has those. It is a small community project under MIT, built on `material_ui`. The owner knows it from an app that uses it without trouble. If the project stops, we replace single widgets in one package.
- Sources: <https://pub.dev/packages/material_ui/changelog>, <https://pub.dev/packages/material_3_expressive>, <https://m3.material.io/develop/flutter>
