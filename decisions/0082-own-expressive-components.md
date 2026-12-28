# ADR-0082: Our own Material 3 Expressive components

- Status: Proposed
- Date: 2026-12-28

## Context

ADR-0035 puts our own code last, after the plain component from `material_ui`. The navigation rail showed what that costs. The plain one can't put the label inside the indicator, and the one from `material_3_expressive` 1.2.5 fails with a screen reader. The Flutter team has an open issue for an expressive rail, without a date.

The owner wants the look of Material 3 Expressive to be complete, and asked for a rail based on the code of Compose Material 3 and its documentation. More components will follow.

## Decision

- Components that we write ourselves live in `packages/m3e`. They know nothing about Bayun: no colours, texts or data of the app.
- We may **port** them from Compose Material 3. This is not clean room. Compose is a library, not a project similar to Bayun (ADR-0034), and its license, Apache 2.0, allows it.
- The whole package is under **Apache 2.0**, not MPL-2.0 like the rest of the app. A ported file keeps the notice of its authors and says that it was changed. `PROVENANCE.md` names the files and the commit.
- Only `packages/design` imports `packages/m3e`. Screens still take components only from `packages/design`.
- The README of the package lists for each component every difference from Compose and the Material guidelines with its reason, and the parts that wait. It also lists the expressive components that aren't ported.
- Accessibility (ADR-0063) comes before being faithful to the original.
- ADR-0035 changes in one point. The order is now: an expressive component in `material_ui`, a single widget from `material_3_expressive`, our own port in `packages/m3e`, the plain one in `material_ui`. The plain one stays when a port isn't worth its cost.
- We port a component when a screen needs it, not in advance. When `material_ui` gets the same one and it passes our checks, we delete ours.

## Options considered

- **Our components inside `packages/design`:** one package less, but it would mix two licenses and the look of Bayun with general components.
- **A port of everything that is missing:** a complete set, but up to 34 thousand lines by our estimate, each to be checked on a phone, in a browser and with a screen reader. The Flutter team is working on the same components.
- **A fork of `material_ui` or `material_3_expressive`:** we would have to follow all of its changes for the sake of a few widgets.
- **Waiting for Flutter:** no work, but no date either.

## Consequences

- The licenses screen shows the package with its authors, because Flutter collects the license of every package.
- We maintain this code until Flutter has its own. Compose will change, and we won't follow it automatically.
- Giving a port to Flutter may be harder than giving code that is entirely ours, because Flutter is under a BSD license. We haven't checked if they would take it.
- Sources: <https://github.com/androidx/androidx/tree/androidx-main/compose/material3/material3>, <https://m3.material.io/components/navigation-rail/overview>, <https://github.com/flutter/flutter/issues/184944>
