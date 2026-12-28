# RCM-SAR Station 59 — Website

The public website for RCM-SAR Station 59 (Deep Bay), operated by the
Lighthouse Country Marine Rescue Society. Replaces the legacy WordPress site.

## Stack

- [Astro](https://astro.build) — static site generator, no runtime backend
- Tailwind CSS 4 (via `@tailwindcss/vite`)
- News posts: Markdown files in `src/content/news/` (Astro content collection)
- Hosted on **Cloudflare Pages** — builds from this repo automatically
- News editing: [Pages CMS](https://pagescms.org) (`.pages.yml`) — sign in with
  a GitHub account that has repo access; saving a post commits to the repo and
  triggers a rebuild. **Editor's guide for non-technical members:
  [NEWS-EDITING.md](NEWS-EDITING.md)**

## Commands

- `npm install`
- `npm run dev` — dev server
- `npm run build` — production build to `dist/`
- `npm run preview` — preview the production build

## Pre-launch checklist

The site currently blocks search indexing (`PRE_LAUNCH` in
`src/layouts/Base.astro`, plus `public/robots.txt`). At cutover:

1. Set `PRE_LAUNCH = false` in `src/layouts/Base.astro`
2. Delete `public/robots.txt` (or change to `Allow: /`)
3. Point `rcmsar59.ca` DNS at the Cloudflare Pages project

## Ownership

This repo lives under the `rcmsar59` GitHub organization owned by the society
(service account `rcmsar59-admin`, notifications to `it@rcmsar59.ca`).
The member portal (app, not content) is a separate project:
`github.com/daver650-maker/Station59-Portal` → portal.rcmsar59.ca.
