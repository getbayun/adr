# ADR-0044: Reader settings

- Status: Proposed
- Date: 2026-12-26

## Context

Need 4: manga, comics and webtoons need different settings, also depending on the device.

## Decision

- We pick a setting in this order: series, library, profile default. At each level, an entry for the given device takes priority.
- The reading direction from metadata is a hint when the user hasn't set anything.
- A change made in the reader applies to the current series. A "Set everywhere" button changes the default.

## Options considered

- Named sets of settings: flexible, but harder to understand.
- Global settings only: they don't meet the need.

## Consequences

- The settings screen has to show where the current value comes from.
