# Technical overview

This document describes the publicly shareable technical structure of StarPath. It is a project case study, not a source-code release.

## Application technologies

- **JavaScript (modern ES modules):** application and game logic.
- **HTML5 and CSS3:** interface structure and styling.
- **HTML5 Canvas 2D:** board, arrows, and zoom interactions.
- **SVG:** programmatically generated graphics for 200 objects.
- **Vite:** development tooling.
- **Capacitor 8:** Android packaging and native bridge.
- **Android Studio and Gradle:** Android project build workflow.

## Level-generation workflow

Node.js scripts generate arrows from shapes and check whether generated levels are solvable. The project includes custom unit tests for the 200-level set and a one-year daily-puzzle set.

## Android integrations

- Google AdMob: rewarded and interstitial ads.
- Google UMP: GDPR consent flow.
- Google Play Console: closed testing and production publishing.

## Localization and interface

The game supports Turkish and English. Language selection can follow the device language. The interface includes light and dark themes and a portrait tablet layout.

## Public repository boundary

This repository intentionally excludes:
- Game source code
- Android signing keys and keystores
- API keys, tokens, and credentials
- Private build configuration
- Advertising identifiers and sensitive integration values
