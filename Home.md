# micahgen2.com uwu

Welcome to the wiki for Micah's personal site — https://micahgen2.com :3

## What is this site?

A pink personal site. Static HTML, CSS, and a little JavaScript, with a
couple of Cloudflare Pages Functions doing the dynamic bits. No build
step, no framework, no database. The files in the repo are the site.

Live at https://micahgen2.com, hosted on Cloudflare Pages from the
[micahgen2/micahgen2.github.io](https://github.com/micahgen2/micahgen2.github.io)
repo. Pushes to `main` deploy automatically.

## Pages

- **Home** (`index.html`) — the homepage
- **Now** (`now.html`) — what Micah is up to lately
- **Blog** (`blog.html` + `blog/`) — plain HTML posts, with an RSS feed
  at https://micahgen2.com/feed.xml
- **Guestbook** (`guestbook.html`) — sign it by opening a GitHub issue;
  entries are fetched from open issues on the repo, no backend
- **Search** (`search.html`) — site search over a static index, with
  shareable `?q=` links. Press `/` anywhere to focus it
- **Terms** (`tos.html`) and a custom **404** page

## Features

- **Dark-pink theme toggle** on every page. Remembers your choice and
  respects your system preference on first visit
- **Site search** at https://micahgen2.com/search
- **Blog filter**, plus reading aids on posts: progress bar, estimated
  reading time, copy-link button
- **Spotify now-playing card** on the homepage (says "nothing's playing
  rn" when idle), powered by a Cloudflare Pages Function
- **Guestbook backed by GitHub Issues**
- **RSS feed**, sitemap, web app manifest, print styles
- **curl easter egg**: `curl https://micahgen2.com` returns ASCII art
  instead of HTML. Try it uwu

## Repo structure

- `index.html`, `now.html`, `blog.html`, `guestbook.html`,
  `search.html`, `tos.html`, `404.html` — the pages
- `blog/` — blog posts, one plain HTML file each
- `feed.xml` — RSS feed for the blog
- `assets/css/` — `style.css` is the main look, `features.css` is the
  newer stuff (dark-pink theme, search, reading aids)
- `assets/js/` — `features.js` powers the theme toggle, search, blog
  filter, and post reading aids
- `functions/` — Cloudflare Pages Functions:
  - `functions/api/now-playing.js` — Spotify now-playing card (setup
    notes in `docs/spotify-now-playing.md`)
  - `functions/_middleware.js` — the curl easter egg
- `manifest.webmanifest`, `sitemap.xml`, `robots.txt`, `favicon.svg`,
  `og-image.png` — the usual site plumbing
- `docs/` — notes for future Micah, including how to add a blog post

## Running it locally

It's static, so any file server works:

```bash
git clone https://github.com/micahgen2/micahgen2.github.io.git
cd micahgen2.github.io
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Note the Pages Functions
(now-playing, curl easter egg) only run on Cloudflare, so locally the
Spotify card just stays quiet.

## Adding a blog post

Short version: copy a post in `blog/`, add a card in `blog.html`, an
item in `feed.xml`, a URL in `sitemap.xml`, and an entry in the search
index in `search.html`. Full steps in `docs/blog.md` in the repo.

## Deployment and changes

Cloudflare Pages, connected to the repo. Pushes to `main` deploy
automatically, no build command.

Changes go through a branch and a pull request into `main`, reviewed
before merging. No direct pushes to main, that's the rule uwu >w<

## Open source

MIT License. Source:
https://github.com/micahgen2/micahgen2.github.io

Fork it, steal ideas from it, break it, make it yours :3