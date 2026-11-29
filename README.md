# Stretch & Gym

Personal stretching, pull-up and workout tracker. Installable web app that works offline.

- Open https://dboandl.github.io/stretch-gym/ in Chrome on Android, then menu → **Add to Home screen** (or **Install app**).
- Data is stored on the phone. If a GitHub repo and token are set in **Sync** (top right), new entries are also copied to that private repo whenever the phone is online.
- No build step: `index.html` (app), `sync.js` (offline-first sync via the GitHub Git Data API), `sw.js` (offline copy).
- The version number at the top right opens the **Version** screen: an Update button and the change history. History entries are not in this public code: they are `changes/<id>.json` files in the private data repo and arrive with Sync.
- **Flexibility check** (Daily tab, weekly reminder card): 7 tests, each with an animated figure, a 10-second camera countdown and a measurement. Saved as `checks/<date>.json` plus `checks/<date>-<test>.jpg` in the private data repo; Claude reads them when working on the app and adjusts the stretches. "New to try" holds the newest stretches.
