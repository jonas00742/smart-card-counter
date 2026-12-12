# Smart Card Counter

A **Progressive Web App (PWA)** that replaces pen and paper for a round-based trick-taking card game ("Stich Zähler"). It handles setup, bidding, scoring and the final ranking, so players can focus on the cards.

Built with plain JavaScript (ES modules), HTML and CSS. There is no framework and no build step. The app UI is in German.

<!-- Screenshot: add one to assets/ and reference it here, e.g. ![Game table](assets/screenshot-table.png) -->

## The game in short

- **13 rounds.** The hand size grows from 1 to 7 cards and then shrinks back to 1 (`1 → 2 → … → 7 → … → 2 → 1`).
- At the start of each round, every player **bids** how many tricks they will win.
- **Scoring:** an exact bid earns **5 bonus points + the tricks won**. A missed bid costs **points equal to the deviation** (bid 3, won 1 = −2).
- The player with the highest total after round 13 wins.

The full rules are in [`documentation/GameRules.md`](documentation/GameRules.md) (German).

## Features

- **Player pool and setup:** add and remove players, pick the active ones, set the seating order by drag and drop, and choose the dealer. The dealer rotates automatically each round.
- **Live score table:** 13 rows × players, with a sticky header that shows each player's bid while tricks are being entered, an overview dialog of all bids, highlighting of the current round and dealer, and a crown for the leader.
- **Smart input:** a bottom sheet with large number buttons (no keyboard needed during play), automatic completion of the last missing value, and an "everyone was right" shortcut.
- **Score engine:** points are calculated automatically, with a ranking overlay and medals at any time.
- **Edit mode:** correct earlier rounds, and all following rounds and totals are recalculated.
- **Final standings:** a podium screen with the final ranking after round 13.
- **Auto-save:** the game state is stored in `localStorage`, so an interrupted game can be resumed exactly where it stopped.
- **Offline-first and installable:** a service worker caches all assets, and the app can be installed to the home screen.

The complete specification is in [`documentation/Requirements.md`](documentation/Requirements.md) (German).

## Tech stack

- Vanilla **JavaScript** (ES modules), **HTML5**, **CSS3**
- **Service Worker** and **Web App Manifest** for offline use and installation
- **`localStorage`** for persistence
- No dependencies, no bundler

## Project structure

```
index.html            App shell
manifest.json         PWA manifest
sw.js                 Service worker (asset caching, updates)
css/style.css         Styles
js/
  app.js              Entry point, wires model, view and controllers
  config.js           Game constants (card sequence, bonus points)
  model.js            Game state and persistence
  view.js             Rendering entry for the views
  controllers/        App, setup and round logic
  components/         Setup view, game table, input modal, feedback dialogs
  core/               Event bus, events, score engine, auto-fill service
  utils/              DOM helpers
documentation/        Game rules and requirements (German)
```

The code follows a small MVC-style split. Controllers communicate with the views through an event bus.

## Run locally

ES modules and service workers need to be served over HTTP, so opening `index.html` directly from the file system will not work. Any static server will do:

```bash
git clone https://github.com/jonas00742/smart-card-counter.git
cd smart-card-counter
python -m http.server 8000
```

Then open <http://localhost:8000>.

The app is also deployed with GitHub Pages straight from the `master` branch.

## Notes

- After changing any cached file, bump `CACHE_NAME` in `sw.js` so installed clients pick up the update.
- This is a personal project for playing at the table, built with a mobile-first, one-handed use case in mind.
