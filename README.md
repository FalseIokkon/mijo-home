# mijo-home

Landing page for [mijo.fyi](https://mijo.fyi). Static files, no build step.

- `index.html`: the landing page.
- `twitch/index.html`: the spoiler-free VOD player and YouTube live + Twitch chat view, served at [mijo.fyi/twitch/](https://mijo.fyi/twitch/). It is a copy of `vod_player/index.html` from the dota-website repo; copy it over again after changing it there.

Every push to `main` deploys to GitHub Pages via `.github/workflows/deploy.yaml`.
