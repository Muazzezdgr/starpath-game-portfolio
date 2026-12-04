# ✦ STARPATH

### A published Android puzzle game — built with JavaScript and web technologies.

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.cfu.starpath">
    <img src="https://img.shields.io/badge/Google%20Play-View%20StarPath-34A853?style=for-the-badge&logo=googleplay&logoColor=white" alt="View StarPath on Google Play">
  </a>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Source%20Code-Not%20Published-64748b?style=for-the-badge&logo=github&logoColor=white" alt="Source code not published">
</p>

<p align="center"><strong>200 Levels · 20 Worlds · Daily Puzzles · Turkish & English</strong></p>

> **Portfolio case study only.** This repository intentionally excludes the game's source code, signing keys, credentials, private configuration and advertising identifiers.

## ✦ Project showcase

A responsive project showcase website is included in [`index.html`](index.html). It presents StarPath's features, technology stack and engineering approach.

When GitHub Pages is enabled for this repository, the site can be published at:
**https://muazzezdgr.github.io/starpath-game-portfolio/**

## About the game

StarPath is an Android puzzle game built with a web-based technology stack and packaged for Android.

### Game features
- 200 levels across 20 worlds
- Daily puzzles
- Timed levels
- Trophy system
- Turkish and English language support
- Light and dark themes

**[Play StarPath on Google Play](https://play.google.com/store/apps/details?id=com.cfu.starpath)**

## Technology stack

| Area | Technology |
|---|---|
| Programming language | JavaScript (modern ES modules) |
| Interface | HTML5, CSS3 |
| Game rendering | HTML5 Canvas 2D, SVG |
| Development tooling | Vite |
| Android packaging | Capacitor 8, Android Studio, Gradle |
| Level generation | Node.js scripts |
| Advertising | Google AdMob |
| Consent management | Google UMP |
| End-to-end testing | Playwright |
| Publishing | Google Play Console |

## Engineering highlights

- **Rendering:** Canvas 2D draws the board and arrows and supports zoom interactions. SVG graphics for 200 objects are generated programmatically.
- **Level generation:** Node.js scripts generate arrows from shapes and run solvability checks.
- **Testing:** Custom unit tests cover the 200-level set and a one-year daily-puzzle set. Playwright is used for end-to-end tests, alongside performance tests simulating lower-end phone hardware.
- **Android delivery:** Capacitor 8, Android Studio and Gradle are used for Android packaging.

## Selected technical challenges

- Zoom stuttering on lower-end phones
- Incorrect arrow selection during rapid taps
- Automated solvability checks for generated levels
- Portrait layout on tablets
- Device-language detection

## Documentation

- [Technical overview](docs/TECHNICAL_OVERVIEW.md)
- [Testing strategy](docs/TESTING.md)

## Links

- [Google Play listing](https://play.google.com/store/apps/details?id=com.cfu.starpath)
- [GitHub profile](https://github.com/Muazzezdgr)

---

<p align="center"><sub>StarPath · Public portfolio case study · Source code intentionally excluded</sub></p>
