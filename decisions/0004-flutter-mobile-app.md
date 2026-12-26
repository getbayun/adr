# ADR-0004: Mobile app in Flutter

- Status: Accepted
- Date: 2026-12-26

## Context

A good mobile app is meant to set the project apart. It needs a smooth reader, offline mode and background playback on Android and iOS.

## Decision

We write the mobile app in Flutter.

## Options considered

- Dioxus or Tauri: one language, but a WebView interface and less mature mobile support.
- React Native: mature, but the owner chose Flutter.
- Two native apps: the best integration and twice the work.

## Consequences

- One codebase for Android and iOS.
- A second language in the project (Dart).
- EPUB will need a WebView or Readium, and Android Auto and CarPlay will need native code.
