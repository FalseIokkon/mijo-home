# mijo-home

Landing page for [mijo.fyi](https://mijo.fyi). Static files, no build step.

- `index.html`: the landing page.
- `twitch/index.html`: the spoiler-free VOD player and YouTube live + Twitch chat view, served at [mijo.fyi/twitch/](https://mijo.fyi/twitch/). This is the only copy; the dota-website Discord bot links to it through `VOD_PLAYER_URL`.

Every push to `main` deploys to GitHub Pages via `.github/workflows/deploy.yaml`.
