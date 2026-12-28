# Reel Dinner table kit pictures

Served by GitHub Pages at https://kits.reeldinner.com. Only the pictures live here: `assets/kits/<film>-<year>/`.
The kit files, the tick list and Save PDF live in jlaw8787/movie-night-spinner, which loads these pictures.

How to add or change a kit: see `docs/KITS-SITE.md` in jlaw8787/movie-night-spinner.
In short: build the kit there, run `node scripts/kits-site.cjs sync`, then commit and push here.

- Pushing here publishes straight away, but nothing shows on reeldinner.com until a kit file there points at it, so it is safe.
- `robots.txt` keeps search engines out. The pictures don't need to be found on their own.
- GitHub Pages caps one site at 1 GB. `node scripts/kits-site.cjs check` in the main repo prints how full this one is.
