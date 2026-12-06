# micahgen2.github.io

Welcome to the wiki for Micah Gentry's personal site — https://micahgen2.github.io/

## What is this site?

A personal site for Micah Gentry, developer and sysadmin. It is built as **MicahOS**, a fake desktop OS that runs in the browser.

## MicahOS

Three modes, switchable from the top bar (saved in your browser):

- **Linux** (default) — dark top panel, dock at the bottom, square-ish windows
- **macOS** — translucent top bar, traffic-light window buttons, rounder windows, dock magnification
- **Classic** — the old scrolling site, with a floating "Desktop" button to go back

### Apps

- **Terminal** — a fake terminal with a typeable prompt. Try `help`, `portal`, `cake`, `sudo`
- **Browser** — an in-site browser that iframes pages. Many sites (GitHub, Twitter, Google) block framing and will stay blank
- **Sandbox** — real Linux in the browser, via Unkernel (Alpine, fresh system every time, nothing saved)
- **Projects, Repos, Homelab, About** — the site's sections, opened as draggable windows
- **Rec Room Spotlight, Timeline, Files**

## Console easter eggs

Open the browser console on the site. There is a styled welcome message, an ASCII "Micah" banner, and an interactive API:

```
micah.help()
micah.whoami()
micah.portal()
micah.cake()
micah.sudo()
micah.konami()
micah.detect()
```

Konami code (up up down down left right left right B A) toggles CRT mode.

## Visitor detection

The console also prints a visitor check on load:

- **Crawler** — detected from the user-agent (Googlebot, Bingbot, Applebot, etc.)
- **Likely VPN / datacenter** — guessed from the ISP/ASN name via an ipwho.is lookup
- **Human visitor** — normal ISP, e.g. a home connection

This only logs in the visitor's own console. Nothing is sent to Micah's server.

## Open source

This site is open source under the MIT License. Source: https://github.com/micahgen2/micahgen2.github.io

Fork it, steal ideas from it, break it, make it yours.

## Mirrors

- GitHub Pages: https://micahgen2.github.io/
- Netlify: https://micahgen2.netlify.app/
- Vercel: https://micahgen2githubio.vercel.app/
- Cloudflare Pages: https://micahgen2.pages.dev/