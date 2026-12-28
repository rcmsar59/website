# Site administrator's guide

For whoever takes over technical administration of the rcmsar59.ca website.
Assumes comfort with basic software development concepts (git, editing code,
running commands) — no prior knowledge of this project's stack needed.

(For non-technical news editing, see NEWS-EDITING.md instead.)

## What this site is

A **static website** — there is no server-side application, no database, and
nothing to patch. The repo builds into plain HTML/CSS/JS files that Cloudflare
serves from its edge network. That is the entire architecture.

| Piece | What | Where |
|---|---|---|
| Framework | Astro 7 (static output) + Tailwind CSS 4 | `package.json`, `astro.config.mjs` |
| Content | `.astro` pages in `src/pages/`, news stories as Markdown in `src/content/news/` | repo |
| Images/media | static files in `public/` — served as-is | repo |
| Hosting | Cloudflare Workers static assets | `wrangler.jsonc` |
| Deploys | automatic on every push to `main` | Cloudflare → git integration |
| News editing UI | Pages CMS (pagescms.org) commits markdown to the repo | `.pages.yml` |
| Repo | github.com/rcmsar59/website | GitHub org `rcmsar59` |

## Accounts and ownership

- **GitHub org `rcmsar59`** — owned by the service account `rcmsar59-admin`
  (registered to `it@rcmsar59.ca`, a Google Workspace collaborative inbox)
  plus human owners. The service account exists so the org never depends on
  one person; its credentials belong in the society's password vault.
- **Cloudflare account** — registered to `it@rcmsar59.ca`; humans are invited
  as members with Administrator role. Hosts the deployment (and eventually
  DNS for rcmsar59.ca at cutover).
- When you take over: get yourself added as an owner of the GitHub org and an
  administrator of the Cloudflare account. When the previous admin leaves,
  remove their access from both — no other "handover" is needed because
  nothing runs on anyone's personal infrastructure.

## Making changes

### Local setup (one time)

1. Install Node.js 22 or newer (<https://nodejs.org>)
2. Clone the repo: `git clone https://github.com/rcmsar59/website.git`
3. `cd website && npm install`
4. `npm run dev` → the site runs at <http://localhost:4321> with live reload

### The daily workflow

1. Edit files locally, check them at localhost:4321
2. `npm run build` — must complete without errors (this is the same command
   Cloudflare runs; if it passes locally it will pass there)
3. Commit and push to `main`
4. Cloudflare rebuilds automatically — live in 1–2 minutes

There is no staging environment. The pre-launch `noindex` means the preview
deployment is effectively private until cutover, so mistakes are cheap. After
launch, consider a `staging` branch — Cloudflare creates preview deployments
for every branch automatically.

### If a deploy breaks something

- The fix is a normal git revert: `git revert <commit>` then push — the
  reverted state deploys a minute later.
- Or in the Cloudflare dashboard: the Workers/Pages project keeps deployment
  history and can roll back to any previous deployment directly.

## Where things live (a map for edits)

| You want to change... | Edit |
|---|---|
| Text on a page | the matching file in `src/pages/` (plain HTML-ish markup) |
| Site header, footer, nav, emergency strip | `src/layouts/Base.astro` |
| Colors (navy/rescue palette) | `src/styles/global.css` (`@theme` block) |
| News stories | `src/content/news/*.md` — but editors should use Pages CMS |
| Homepage hero video/poster | files in `public/videos/`, `public/images/` + markup in `src/pages/index.astro` |
| Which news fields the CMS offers | `.pages.yml` |
| The member portal link | it's an external link to portal.rcmsar59.ca in `Base.astro` — the portal is a separate project, not part of this repo |

Conventions worth knowing:

- **Trailing slashes:** internal links use `/page/` form (Astro's default output)
- **Images:** compress before committing — aim for ≤1600px wide and well under
  1MB. ffmpeg does this fine (see below); any image tool works
- **News post dates** are UTC — posts are sorted by the `date` frontmatter field

### Useful ffmpeg one-liners

ffmpeg is not installed globally; the repo has a copy at
`node_modules/ffmpeg-static/ffmpeg.exe` (after `npm install`).

```bash
# Compress a photo for web use
ffmpeg -i input.jpg -vf "scale=1600:-2" -q:v 3 output.jpg

# Compress video for the hero (strip audio, faststart for instant playback)
ffmpeg -i input.mp4 -c:v libx264 -crf 29 -preset medium -an -movflags +faststart output.mp4
```

## Launch cutover checklist (when the board approves)

1. `src/layouts/Base.astro` → set `PRE_LAUNCH = false`
2. `public/robots.txt` → change to `Allow: /` or delete
3. Move DNS for rcmsar59.ca off BareMetal's nameservers (currently only
   editable through their support tickets) into the society's Cloudflare
   account — note the MX records point at Google Workspace and must be
   recreated exactly
4. Cloudflare Workers project → add custom domain `rcmsar59.ca` (+ `www`)
5. Retire the BareMetal hosting once verified; decide the fate of unit59.ca

## Using AI assistants on this project

The repo is intentionally tool-agnostic. `AGENTS.md` at the repo root carries
the project-specific facts (commands, conventions, gotchas) in the format most
AI coding tools read automatically — Claude Code, Cursor, Copilot, Devin,
ChatGPT-based tools. Keep it current when you change how the project works and
any AI (or new developer) will be productive immediately.

Practical advice: give the AI the whole repo as context, describe what you
want in plain language, and have it explain changes you don't understand
before applying them. Nothing in this project requires any specific vendor's
tooling.
