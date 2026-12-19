# CLAUDE.md

Git Factory: a static React 18 + Vite single-page app that browses, filters, copies and exports (PDF/HTML) a list of Git commands, deployed to Netlify.

## Commands

- `npm install`: install (CI uses `npm ci` with `package-lock.json`).
- `npm run dev`: Vite dev server on `0.0.0.0`. The PWA service worker is enabled in dev too.
- `npm run build`: production build to `dist/` (runs the SEO plugin and generates the service worker).
- `npm run preview`: serve the built `dist/` locally.

No test or lint script exists. `npm run build` is the check.

## Layout

- `src/assets/commandsData.js`: the command list. The single data source for the UI and the static SEO copy.
- `src/components/`: UI (`CommandsList`, `CommandCard`, `Header`, `Footer`, `LearnMore`, `MustRead`).
- `src/utils/`: filtering, copy, download, meta tags, first-time guide.
- `src/App.jsx`, `src/index.jsx`: app root.
- `vite-plugin-seo.js`: writes a crawlable copy of the command list into `index.html` at build time. `SITE_URL` env wins over Netlify's `URL`.
- `vite.config.js`: React, `vite-plugin-seo`, `VitePWA` (autoUpdate) and the web manifest.
- `netlify.toml`: SPA fallback redirect and security/cache headers.
- `.github/workflows/`: `deploy.yml` (PR previews, production on push to `main`), `add-tag.yaml` (version bump on push to `main`), `full-secret-scan.yml` (weekly).

## Rules

- Add or edit commands only in `commandsData.js`. `vite-plugin-seo.js` and the filter utilities import it, so one edit updates the UI and the SEO copy.
- Do not bump `package.json` `version` by hand on `main`. `add-tag.yaml` increments it on every push to `main` (patch, rolling to the next minor after 9) and creates a tag of the same number.
- Netlify's own Git auto-build is disabled. Deploys happen only through `deploy.yml`, which needs the secrets `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` and the optional variable `SITE_URL`.
- `.env` is gitignored. Do not commit it.

## Done means

- `npm run build` succeeds.
- For UI changes, check the affected view in `npm run dev`. There are no automated UI tests.
- Changes to `commandsData.js` keep the category and difficulty fields that the filters use.
