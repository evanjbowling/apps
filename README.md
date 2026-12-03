# apps

Small, client-side-only single-page apps, served with GitHub Pages: https://evanjbowling.github.io/apps/

- time-percent: https://evanjbowling.github.io/apps/time-percent/
- time-visualizer: https://evanjbowling.github.io/apps/time-visualizer/
- yearly-calendar: https://evanjbowling.github.io/apps/yearly-calendar/
- morse-code: https://evanjbowling.github.io/apps/morse-code/
- roman-numeral-explorer: https://evanjbowling.github.io/apps/roman-numeral-explorer/
- ascii-explorer: https://evanjbowling.github.io/apps/ascii-explorer/

## Adding an app

1. Create a folder `<app-name>/` with a self-contained `index.html` (no server side).
   If the app has a build step, keep its source in `<app-name>/src/` and commit the built `index.html` to `<app-name>/`.
2. Add a link to it in the top-level `index.html`, with a one-line description in the link's `title`, and a line in this README.
