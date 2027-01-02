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
  as members with Administrator role. Hosts the deployment AND the DNS zone
  for rcmsar59.ca.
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

There is no staging environment — `main` IS the live site, so check changes
at localhost:4321 before pushing. If that ever feels too risky, create a
`staging` branch: Cloudflare builds preview deployments for branches
automatically.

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

## Domain and DNS (post-cutover state)

Cutover completed 2027-01-01. Current state:

- **Domain registrar: BareMetal** — registration stays there; only DNS
  hosting moved. Renewals must keep happening at BareMetal or the domain
  expires (auto-renew ON for the domain).
- **DNS zone: Cloudflare** (society account) — edit records in the
  Cloudflare dashboard, not BareMetal's panel. Recreated records include
  MX → Google Workspace (email), `portal` CNAME → Railway, and the Resend
  email service records.
- **Custom domains:** `rcmsar59.ca` + `www.rcmsar59.ca` are attached to the
  Worker via the `routes` block in `wrangler.jsonc` — managed as code, not
  in the dashboard. Canonical tags point at the apex.
- **BareMetal web hosting:** still running but orphaned — nothing points to
  it. Prepaid until Nov 2027; ensure auto-renew is OFF and it can simply
  lapse (or cancel it — no prorated refund likely).
- **Pending decisions:** the fate of `unit59.ca` (dead domain the old site
  linked to), and optional hardening — DNSSEC (Cloudflare toggle + DS
  record at BareMetal), and Google Workspace SPF/DKIM records which were
  never configured.

### If you ever need to move the domain again

The zone's authoritative records are exactly what the Cloudflare dashboard
shows — export or screenshot them before changing nameservers. The MX and
`portal` records are the two that must survive any migration intact.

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
