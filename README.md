# Snake Xenzia Reborn

![Snake Xenzia Reborn — game preview](social-card.png)

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-Web-222222)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Tests](https://img.shields.io/badge/browser_checks-39_passed-2ea44f)

A modern, mobile-first reimagining of the classic Nokia Snake Xenzia experience. Built from the ground up as a lightweight browser game, it combines nostalgic pixel-art visuals and tactile phone controls with a 25-level campaign, five distinct worlds, smooth movement, and persistent progression.

The goal is to preserve the simplicity and character of the original arcade experience while making it playable on modern desktop and mobile browsers — without a game engine, external runtime dependencies, or installation.

> **Play locally:** download this repository and open `index.html` in your browser. A public demo link can be added here once the game is deployed.

## Features

- **Classic Mode:** endless Snake gameplay with wrap-around boundaries and increasing speed.
- **Campaign Mode:** 25 levels across five progressively harder worlds.
- **SNAKE Collection:** earn one letter for completing each world; collect all five to finish the campaign.
- **Pixel Hearts:** start with two hearts, earn extra hearts through progression, and carry up to five at a time.
- **Checkpoint System:** retry the current level or restart the current world when all hearts are lost, without losing previously completed worlds.
- **Smooth Gameplay:** interpolated movement, buffered directional input, early-turn correction, and grid-based collision detection.
- **Retro Phone Interface:** pixel-art LCD, integrated directional pad, and synthesized arcade sound effects.
- **Mobile-first Controls:** large touch targets, swipe gestures, responsive portrait and landscape layouts, and an optional expanded game view.
- **Persistent Progress:** campaign progress, high scores, speed, and sound preferences stored locally in the browser.
- **Protected Reset:** a deliberate confirmation step prevents accidental deletion of campaign progress.
- **Offline Play:** the standalone HTML file runs without an internet connection.

## Campaign Worlds

| World | Levels | Reward | Difficulty progression |
| :--- | :---: | :---: | :--- |
| Classic Nokia | 1–5 | **S** | Original retro experience |
| Jade Ruins | 6–10 | **N** | Faster movement and higher targets |
| Amber Dunes | 11–15 | **A** | Increased challenge |
| Midnight Circuit | 16–20 | **K** | Higher speed and score requirements |
| Crimson Crown | 21–25 | **E** | Final and most demanding world |

Each world contains five levels, a distinct visual identity, and progressively adjusted speed and score targets. Completing all five worlds unlocks the final victory screen.

### Hearts and Checkpoints

- A new campaign begins with **2 hearts**.
- Losing a heart while another remains restarts the current level.
- Losing the last heart resets the current world to its first level and restores two hearts for the next attempt.
- Every three newly cleared levels award one additional heart, up to a maximum of **5 hearts**.
- Replaying previously cleared levels does not award duplicate hearts.
- Completed worlds and collected letters are preserved.
- To restart the entire campaign, open the progress settings and type `SNAKE` to confirm.

## Controls

| Action | Desktop | Mobile |
| :--- | :--- | :--- |
| Move | Arrow keys / WASD / 2, 4, 6, 8 | Directional pad or swipe |
| Select / start / confirm | Enter / Space / 5 | Center OK button |
| Pause / resume | P | OK button during play |
| Back / menu | Esc / Backspace | Menu control |
| Toggle sound | M / * | Sound icon |
| Change speed | # / in-game menu | In-game menu |
| Expand / restore view | Expand icon | Expand icon |

The original phone-style layout is the default. Expanded mode removes the phone frame while keeping the game and touch controls accessible. Escape exits expanded mode.

## Technical Architecture

| Technology | Responsibility |
| :--- | :--- |
| HTML5 Canvas | Pixel-art rendering, game field, HUD, and menus |
| Vanilla JavaScript | Game loop, state machine, movement, collisions, scoring, and progression |
| CSS3 | Responsive phone shell, integrated D-pad, and expanded layout |
| Web Audio API | Procedurally synthesized retro sound effects |
| LocalStorage | Local campaign checkpoints, high scores, and preferences |
| Python 3 | Optional publishing utility and development tests |
| Playwright + Chromium | Automated browser validation |

Game logic operates on a 24 × 28 grid, while `requestAnimationFrame` drives visual updates. The movement engine interpolates between cells while keeping collision and food checks grid-aligned. Input buffering and early-turn correction improve responsiveness without allowing immediate direction reversals.

Campaign levels are generated from reusable level templates and world configurations. An explicit state machine manages the menu, gameplay, pause, stage transitions, death, and victory. Checkpoint updates are persisted when campaign progress changes.

The runtime is self-contained in a single HTML file. No npm install, backend service, database, external assets, or build step is required to play.

## Getting Started

### Play offline

1. Download the repository using **Code → Download ZIP** or clone it with Git.
2. Extract the archive if needed.
3. Open `index.html` in a modern browser.

### Run a local development server (optional)

From the project directory, with Python 3 installed:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

Progress is stored in the current browser and origin. Changing the hosting domain, browser, or local file location may separate saved progress. If browser storage is unavailable, persistence is not guaranteed.

## Project Structure

```text
snake-xenzia-reborn/
├── index.html           # Self-contained game: HTML, CSS and JavaScript
├── favicon.svg          # Site icon
├── social-card.png      # Social sharing image
├── robots.txt           # Crawler directives
├── prepare_publish.py   # Static deployment preparation
├── test_browser.py      # Browser regression tests
├── TEST_RESULTS.md      # Validation report
└── README.md
```

## Deployment — GitHub Pages

The game can be hosted on any static hosting platform, including GitHub Pages.

1. Create a public GitHub repository named `snake-xenzia-reborn` and upload the project files.
2. Generate the publish-ready website using your actual public HTTPS address:

   ```bash
   python prepare_publish.py https://YOUR-USERNAME.github.io/snake-xenzia-reborn/ --creator "Your Public Name"
   ```

   Replace `YOUR-USERNAME` and `Your Public Name` with your own details. The creator argument is optional. The script generates a `publish/` directory; it does not deploy anything itself.
3. Copy the contents of `publish/` into a `docs/` folder in your repository and commit it to `main`.
4. In the repository's **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/docs`, and save.
5. Verify the public URL, check that the game works, and add the live link to this README and the repository's About section.

When using a project subdirectory, `robots.txt` is recognized at the domain root, not at the project URL. Configure root-level crawler rules if you control the domain.

## SEO & AI Search Discoverability

The publishing setup includes:

- Descriptive page title, metadata, and crawlable HTML game information in Arabic and English.
- Open Graph and Twitter Card metadata, with a 1200 × 630 social sharing image.
- `VideoGame` JSON-LD structured data and optional creator attribution.
- Canonical URL and XML sitemap generated from the real deployment address.
- Crawler directives that allow search-engine and AI search discovery.

After deployment, verify the site in Google Search Console and Bing Webmaster Tools, submit the sitemap, and check the public page on mobile. These measures support discoverability but do not guarantee indexing, ranking, rich results, or citations in AI-generated answers.

## Testing & Quality Assurance

The V6 development validation recorded **39 passing browser checks**, plus a JavaScript syntax check and a deployment-builder check.

| Validation area | Recorded result |
| :--- | :--- |
| Hearts, rewards, checkpoints, and letter unlocking | Passed |
| Responsive layout and touch targets across seven viewport sizes | Passed |
| Touch gameplay and expanded view | Passed |
| Protected reset and optional information dialog | Passed |
| Uncaught JavaScript errors during browser checks | None observed |
| Save/reload logic | Passed with simulated localStorage |
| JavaScript syntax and deployment builder | Passed |

See [TEST_RESULTS.md](TEST_RESULTS.md) for the detailed report. To rerun the browser suite on Linux with Chromium installed at `/usr/bin/chromium`:

```bash
python -m pip install playwright
python test_browser.py
```

**Release status:** ready for public preview. Real-device testing, iOS Safari validation, real-origin persistence, public deployment verification, and complete human playthroughs of all 25 levels remain recommended before calling this a production-validated release.

## Roadmap

Potential future improvements include real-device compatibility testing, additional playtesting and difficulty balancing, improved accessibility, and a more modular source structure as the game grows.

## Feedback

Found a bug or have a suggestion? Open a GitHub issue with your browser, device, steps to reproduce, and a screenshot if available. If the game brings back good memories, consider starring the repository.

## License & Trademark Notice

This repository is an independent, unofficial fan-made recreation inspired by the classic Nokia Snake Xenzia game. It is not affiliated with, endorsed by, or sponsored by Nokia. Nokia and Snake Xenzia names, trademarks, and associated original assets belong to their respective rights holders.

No open-source license is currently granted by this README. Public repository access does not itself authorize redistribution or commercial reuse of the project's original code. Third-party rights remain unaffected; review trademark and asset permissions before commercial distribution.

---

**Built for the nostalgia. Engineered for the modern web.**
