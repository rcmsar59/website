# Project: RCM-SAR Station 59 public website

Astro 7 static site + Tailwind CSS 4 (`@tailwindcss/vite`). No backend, no
database — the build output in `dist/` is the whole site. Human-oriented
docs: `ADMIN-GUIDE.md` (technical admin) and `NEWS-EDITING.md` (editors).

## Architecture

- Pages are `.astro` files in `src/pages/`; shared shell (header, nav, footer,
  emergency strip, `<head>`) is `src/layouts/Base.astro`.
- News stories: markdown in `src/content/news/`, schema in
  `src/content.config.ts` (title, date, description, image). Stories are
  edited by non-technical members through Pages CMS (`.pages.yml`) which
  commits to this repo — expect pull/rebase noise from `(via Pages CMS)`
  commits; always `git pull --rebase` before pushing.
- Images/media are unoptimized static files in `public/` — compress media
  BEFORE committing (target ≤1600px, well under 1 MB). ffmpeg is available at
  `node_modules/ffmpeg-static/ffmpeg.exe` after npm install.
- Colors come from the `@theme` tokens in `src/styles/global.css`
  (`navy-*`, `rescue-*`) — use them rather than inventing new palette values.
- Site is LIVE at https://rcmsar59.ca (cutover 2027-01-01; zone hosted on
  the society's Cloudflare account, domain still registered at BareMetal).
  Canonical tags point at the apex, so the `*.workers.dev` preview URL stays
  enabled as a backup/preview path without SEO duplicate-content risk.

## Commands

- Dev server: `npm run dev` (port 4321)
- Verify before pushing: `npm run build` must pass — it is exactly what the
  host runs
- Deploy: push to `main` — Cloudflare rebuilds and deploys automatically
  (~1–2 min). Hosting is Cloudflare Workers static assets via `wrangler.jsonc`
  (assets-only, no Worker script).

## Gotchas

- Internal links use trailing slashes (`/join/`); the host 307s the bare form.
- News dates are UTC — format with `timeZone: 'UTC'` to avoid off-by-one days.
- The "Members" links point to portal.rcmsar59.ca — a separate project that
  is NOT part of this repo; never try to implement member features here.
- Photos of children must not show recognizable faces without explicit
  permission — blur faces with ffmpeg crop+boxblur+overlay before publishing
  (example pipeline exists in git history).
- `Incoming Files/` is the user's drop zone for source media — gitignored,
  never commit it, and treat its contents as the user's private originals.

## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
