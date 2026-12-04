# ✦ STARPATH

### A published Android puzzle game — built with JavaScript and web technologies.

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.cfu.starpath">
    <img src="https://img.shields.io/badge/Google%20Play-View%20StarPath-34A853?style=for-the-badge&logo=googleplay&logoColor=white" alt="View StarPath on Google Play">
  </a>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Portfolio-Case%20Study-6D5DFB?style=for-the-badge" alt="Portfolio case study">
</p>

<p align="center">
  <strong>200 Levels&nbsp; · &nbsp;20 Worlds&nbsp; · &nbsp;Daily Puzzles&nbsp; · &nbsp;Turkish & English</strong>
</p>

> **This is a portfolio repository, not the game's source-code repository.** Source files, signing keys, credentials, private configuration, and advertising identifiers are intentionally not published.

## About StarPath

StarPath is an Android puzzle game built with a web-based technology stack and packaged for Android. The project brings together a Canvas-based game renderer, programmatic SVG graphics, automated level generation and validation, and end-to-end testing.

### Game features

- 200 levels across 20 worlds
- Daily puzzles
- Timed levels
- Trophy system
- Turkish and English language support
- Light and dark themes

**[View StarPath on Google Play](https://play.google.com/store/apps/details?id=com.cfu.starpath)**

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

### Game rendering
HTML5 Canvas 2D is used to draw the game board and arrows and to support zoom interactions. SVG graphics for 200 objects are generated programmatically.

### Automated level generation
Node.js scripts generate arrows from shapes and run solvability checks on generated levels. Custom unit tests cover the 200-level set and a one-year daily-puzzle set.

### Test automation
The project uses custom unit tests, Playwright end-to-end tests, and performance tests that simulate lower-end phone hardware.

### Android release workflow
The web application is packaged for Android with Capacitor 8, Android Studio, and Gradle. Google Play Console is used for closed testing and production publishing.

## Technical challenges addressed

| Challenge | Focus |
|---|---|
| Zoom stuttering on lower-end phones | Rendering and interaction performance |
| Incorrect arrow selection during rapid taps | Input handling and hit detection |
| Generated levels must be solvable | Automated validation |
| Portrait layout on tablets | Responsive interface behavior |
| Selecting the language based on device settings | Device-language detection |

## Project documentation

- [Technical overview](docs/TECHNICAL_OVERVIEW.md)
- [Testing strategy](docs/TESTING.md)

## Project link

- **Google Play:** https://play.google.com/store/apps/details?id=com.cfu.starpath
- **GitHub profile:** https://github.com/Muazzezdgr

---

<p align="center"><sub>StarPath · Public portfolio case study · Source code intentionally excluded</sub></p>
