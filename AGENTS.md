# AGENTS.md

A collection of small single-page apps (SPAs), served as static files by GitHub Pages.

## Layout

- `index.html` — the landing page that lists every app.
- `<app-name>/index.html` — one folder per app, served at `/apps/<app-name>/`.
- `<app-name>/src/` — source for apps that have a build step (e.g. Vite). The built output is committed as `<app-name>/index.html`.

## Rules for apps

- Client-side only: no server, no backend, no API keys. Everything runs in the browser.
- Each app ships as a single self-contained `index.html` (inline CSS/JS, or bundled into one file, e.g. with `vite-plugin-singlefile`).
- Use relative paths so the app works under the `/apps/` subpath.

## Adding an app

1. Create `<app-name>/index.html` (and `<app-name>/src/` if it needs a build).
2. Add a link to the list in the top-level `index.html`: a lowercase name, with a one-line description in the `title` attribute.
3. Add a line for it in `README.md`.

## Landing page style

The top-level `index.html` borrows its style from https://evanjbowling.com/css/main.css: Helvetica, `#fefefe` background, a plain `#2e5cb8` bar with a shadow at the top, and bold `#606060` links. Keep it minimal.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` — a new app or feature; `feat!:` for a breaking change (e.g. renaming or removing an app, which breaks its URL)
- `fix:` — a bug fix
- `docs:` — documentation only
- `refactor:` — code changes that don't change behavior
- `style:`, `chore:`, `build:` — formatting, maintenance, build tooling

An optional scope names the app, e.g. `feat(time-percent): show days remaining`.
