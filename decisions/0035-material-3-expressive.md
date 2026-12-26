# ADR-0035: Theme based on Material 3 Expressive

- Status: Proposed
- Date: 2026-12-26

## Context

The owner proposed going straight to Material 3 Expressive (M3E). State checked on 2026-12-26: Material is a separate `material_ui` package from the Flutter team and gets M3E in stages. The changelog up to version 1.11.0 lists a style variant, `IconButton`, `ElevatedButton`, morphing shapes and motion springs. The Material Design site still says that M3E isn't available in Flutter, and only community packages offer full sets.

## Decision

- We design in M3E from the start: large corner radii, grouped lists, buttons that change shape when pressed, spring-based motion.
- We use `material_ui`, not `package:flutter/material.dart`.
- We write what `material_ui` lacks ourselves in a small `packages/design` package. Screens use only that package, so switching to an official component later doesn't touch the screens.
- M3E is the base, and the bookshelf from ADR-0030 is the identity. The colours are ours. Colours from the Android wallpaper can be an option, never the default.
- Decorative motion turns off when the system asks for reduced motion. Readers have no decorative animations.

## Options considered

- Plain M3 and a later change: safer, but the design would have to be done twice.
- A community package as the foundation: complete right away, but the whole look depends on a small project. Single elements are possible after a check against ADR-0016.
- A separate look on iOS: the most native, twice the work.

## Consequences

- We will write a few components ourselves and throw them away one day.
- The app on an iPhone will look like Material.
- Before stage 4 we check the `material_ui` changelog again.
- Sources: <https://pub.dev/packages/material_ui/changelog>, <https://m3.material.io/develop/flutter>
