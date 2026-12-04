# StarPath — Android Puzzle Game

An arrow-based puzzle game for Android. This repository is a **public portfolio case study**; it does not include the game's source code or private configuration.

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.cfu.starpath"><img src="https://img.shields.io/badge/Google_Play-View_the_game-20211f?style=for-the-badge&logo=googleplay&logoColor=white" alt="View on Google Play"></a>
  <img src="https://img.shields.io/badge/Android-Published-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android">
</p>

<p align="center"><strong>200 levels · 20 worlds · Daily puzzles · Turkish & English</strong></p>

**[Open the project website](https://muazzezdgr.github.io/starpath-game-portfolio/)** · **[View on Google Play](https://play.google.com/store/apps/details?id=com.cfu.starpath)**

## Gameplay screenshots

These are the actual screenshots from the game's Google Play listing.

| Puzzle gameplay | Arrow selection |
|---|---|
| ![Puzzle gameplay](https://play-lh.googleusercontent.com/xWFtna9Rc0KnBsWfi823HeEVA-nJJ565baXXvG7lOM1sJ5KPQ6i-uFP8iKTwoBtFyJdMbVmgEbCYpWUYttzL=w526-h296) | ![Arrow selection](https://play-lh.googleusercontent.com/AE3Fsv_5VLXxMrozvEVriU7B1F_Nv1pGeJTI3L1e_jE3K6AgxSMgIXfKHaKaUxqYmqPANqFMxhn5_HH7EbYqRg=w526-h296) |

| Daily puzzle | World progression |
|---|---|
| ![Daily puzzle](https://play-lh.googleusercontent.com/ekEcxNEOBBrprMeGTOVYqVLprzlePh-gVmbrpCE0L0jRZnKnxtz76IR3q1fYTCFn20kC_oTIjqy68xHME6fA=w526-h296) | ![World progression](https://play-lh.googleusercontent.com/Ri79eK2Djzp2qMBt9p_VE3v-6Z7Y0s2w08siM811yr6Pyk-u8Tf9nCxtcGbexbxXYY_OSz0Pg7DxJc1hAm0gKQ=w526-h296) |

## Game overview

StarPath is an arrow-based puzzle: select arrows with a clear path, remove them from the board and reveal the hidden picture underneath.

- 200 levels across 20 worlds
- Daily puzzle mode, streaks and monthly trophies
- Timed levels and trophy progression
- Turkish and English language support
- Light and dark themes
- Zoom and pan controls

## Technology

| Area | Technology |
|---|---|
| Programming | JavaScript (modern ES modules) |
| UI | HTML5, CSS3 |
| Rendering | HTML5 Canvas 2D, SVG |
| Tooling | Vite |
| Android packaging | Capacitor 8, Android Studio, Gradle |
| Level generation | Node.js scripts |
| Advertising / consent | Google AdMob, Google UMP |
| E2E testing | Playwright |
| Publishing | Google Play Console |

## Engineering and testing

- Node.js scripts generate arrows from shapes and verify level solvability.
- SVG graphics for 200 objects are generated programmatically.
- Custom unit tests cover the 200 levels and a one-year daily-puzzle set.
- Playwright end-to-end tests cover application flows.
- Performance tests simulate lower-end phones.

Selected engineering challenges included zoom performance on lower-end devices, rapid-tap selection accuracy, automated solvability validation, portrait tablet layout and device-language selection.

## Repository contents

- `index.html` — responsive project website with real Google Play screenshots
- `docs/TECHNICAL_OVERVIEW.md` — technical overview
- `docs/TESTING.md` — testing strategy

The game's source code, signing keys, credentials, private configuration and advertising identifiers are intentionally not included.

---
*StarPath · Project portfolio*
