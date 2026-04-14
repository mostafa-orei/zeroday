# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ZeroDay is a single-file static website (`index.html`) for a 4-person AI/software collective. There is no build system, no dependencies to install, and no server required — open `index.html` directly in a browser.

## Architecture

The entire site lives in one file: `index.html`. It contains:

- **Inline CSS** (custom properties for theme colors, layout classes, animations)
- **Tailwind CSS** loaded via CDN (`https://cdn.tailwindcss.com`) — no build step
- **Google Fonts** (Inter + Outfit) loaded via CDN
- **Inline JavaScript** at the bottom of `<body>`

### JavaScript SPA Pattern

The site uses a minimal client-side router without any framework:

- `route(event, path)` — intercepts link clicks and calls `renderPage(path)` + `history.pushState`
- `renderPage(path)` — toggles visibility between `#home-view` and `#detail-view`, injects project HTML via `innerHTML`
- `window.onpopstate` — handles browser back/forward
- Views are toggled using `.view-content` / `.view-hidden` CSS classes

Project detail pages (`projects/vanguard`, `projects/nexus`, `projects/forge`, `projects/echo`) and the blog/about routing are all handled inside `renderPage()` via string literals injected into `#detail-content`.

### Key Design Tokens

Defined in `:root`:
- `--accent: #0055FF` (primary blue)
- `--bg: #ffffff`
- `--text: #000000`
- `--text-muted: #6b7280`
- `--border: #f3f4f6`

### Scroll Effects

The scroll listener in JS rotates the fixed logo SVG and pulses the inner diamond shape. The nav fades out after 100px of scroll.

## Sections (within `#home-view`)

1. Hero / Intro
2. Work (4 project rows: Vanguard, Nexus, Forge, Echo)
3. Blog (`#blog`) — 3 static cards with `viewBlog(id)` placeholder alerts
4. Team (`#team`) — 4 member cards
5. Contact (`#contact`) — form with `submitContact()` that replaces the form with a success state (no actual backend)
