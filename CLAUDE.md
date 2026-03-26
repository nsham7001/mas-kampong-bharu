# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file (`index.html`) static SPA for MAS Kampong Bharu — a bilingual EN/BM heritage tourism website for the last traditional Malay village in Kuala Lumpur. Content is managed via Google Sheets (no-code CMS). No build tools, no npm, no frameworks.

## Page Sections (in order)

1. **Announcement bar** — dismissible gold strip; driven by `site_config → announcement`
2. **Nav** — sticky, with hamburger on mobile; labels: Our Story · Visit & Explore · Heritage Walk · Gallery · Plan Your Visit
3. **Hero** — full-viewport, navy bg + optional photo (`hero_photo_url`); compelling headline + dual CTA
4. **Stats strip** — hardcoded: 125+ years, 7 villages, 3× weekly walks, 4.5★
5. **Discover** — 4-card "What To Do" grid (Eat · Walk · Shoot · Learn); static content
6. **Story** — About/heritage narrative; driven by `site_config → about`, `about_2`, `about_photo_url`
7. **Food** — dish cards; driven by `services` Sheet tab
8. **Heritage Walk** — schedule + 5 route stops; static content
9. **Urgency** — "Visit before the city changes" preservation appeal; static content
10. **Gallery** — masonry grid with category filter buttons; driven by `gallery` Sheet tab
11. **Community** — team member cards; driven by `team` Sheet tab
12. **Resources** — 4 educational download cards (PDFs); static content
13. **Visit** — 3-column practical info (transport / best time / walk schedule); static content
14. **Contact** — email, phone, address + Google Maps embed; driven by `site_config`
15. **Footer** — expanded with nav links, socials, last-updated date

## Architecture

**Data flow:**
1. `loadData()` fetches four CSV endpoints from the published Sheet in parallel
2. Parsed rows overwrite the `data` object (which starts as a deep copy of `FALLBACK`)
3. `renderAll()` calls `renderConfig()` → `renderFood()` → `renderGallery()` → `renderTeam()` → `applyI18n()`
4. `setLanguage(l)` updates `lang`, persists to `localStorage`, then calls `renderAll()`

**Key globals:**
- `SHEET_ID` — set to `'YOUR_GOOGLE_SHEET_ID'` until configured; when unconfigured, `loadData()` skips fetch and uses `FALLBACK` directly
- `T` — translations object (`en` / `bm`); all static UI strings; never hardcode visible text in HTML
- `data` — runtime data object: `{ config, food, team, gallery }`
- `lang` — `'en'` or `'bm'`; persisted as `localStorage.siteLang`
- `activeFilter` — current gallery category filter (`'all'` by default)

**Bilingual logic:** `bival(obj, key)` reads `obj[key_bm]` when `lang === 'bm'`, falls back to `obj[key_en]` if the BM value is empty. All dynamic renders go through `bival()`. Static elements use `data-i18n="key"` attributes; `applyI18n()` sets their `textContent` from `T[lang][key]`.

**Security:** All dynamic content passes through `esc()` before DOM insertion to prevent XSS.

## Google Sheet Schema

Fetched as CSV: `https://docs.google.com/spreadsheets/d/${SHEET_ID}/gviz/tq?tqx=out:csv&sheet=TABNAME`

**`site_config`** — `key | value_en | value_bm`

Key fields consumed by `renderConfig()`:
- `business_name`, `hero_photo_url`, `about_photo_url`
- `about`, `about_2` — Story section paragraphs
- `announcement` — dismissible bar text (empty = bar hidden)
- `email`, `phone`, `address`
- `maps_embed_url`, `facebook_url`, `instagram_url`, `twitter_url`
- `last_updated`

**`services`** → renders as **Food Trail** cards via `renderFood()`
`name_en | name_bm | description_en | description_bm | where_en | where_bm | hours | photo_url | badge_en | badge_bm | visible`

**`team`** → renders as **Community Leaders** cards via `renderTeam()`
`name | role_en | role_bm | bio_en | bio_bm | photo_url | visible`

**`gallery`** → renders as masonry **Gallery** via `renderGallery()`
`image_url | caption_en | caption_bm | category | visible`
- `category` must be lowercase: `architecture`, `food`, `culture`, or `people`
- Filtered client-side by `activeFilter`; `initFilters()` wires the `.gf` buttons

## CSS Architecture

Minified single-block `<style>` tag. All layout via CSS Grid and Flexbox; no external CSS.

**Design tokens:**
```css
--navy:   #030257   /* primary dark — nav, hero, stats, walk, footer */
--gold:   #F0CB48   /* accent — announcement bar, hover fills, gold numbers */
--gold-dk:#C9A82A   /* darker gold — labels, badges, links */
--bg:     #FAFAF8   /* off-white — default section background */
--bg2:    #F3F1ED   /* warm grey — alternating sections */
```

**Fonts:** `Cormorant Garamond` (serif, headings/display) + `DM Sans` (sans, body) — Google Fonts.

**Animation:** `.fade` / `.fade.in` via `IntersectionObserver` (`initFadeIn()`). Language switch triggers `lang-swap` CSS animation on `<body>`.

**Responsive breakpoints:** 1000px (2-col discover grid, 1-col walk), 760px (hamburger nav, 1-col grids), 520px (single-col gallery, stacked hero CTAs).

## Key Functions

| Function | Purpose |
|---|---|
| `loadData()` | Fetches all four Sheet tabs; falls back to `FALLBACK` on error or missing ID |
| `renderAll()` | Calls all render functions + `applyI18n()` |
| `renderConfig()` | Applies `site_config` data — hero photo, story text, contact details, socials |
| `renderFood()` | Builds food cards from `data.food` (mapped from `services` tab) |
| `renderGallery()` | Builds gallery items filtered by `activeFilter` |
| `renderTeam()` | Builds community leader cards |
| `applyI18n()` | Iterates `[data-i18n]` elements and sets text from `T[lang]` |
| `setLanguage(l)` | Updates `lang`, persists, triggers crossfade + `renderAll()` |
| `bival(obj, key)` | Returns `key_bm` or falls back to `key_en` based on active `lang` |
| `esc(s)` | HTML-escapes strings before DOM insertion |
| `parseCSV(raw)` | Minimal CSV parser handling quoted fields |
| `initFilters()` | Wires `.gf` gallery filter buttons to `activeFilter` + `renderGallery()` |
| `initNav()` | Scroll shadow on nav, hamburger toggle |
| `initFadeIn()` | `IntersectionObserver` for `.fade` elements |

## Files

| File | Purpose |
|---|---|
| `index.html` | Complete website — all HTML, CSS, JS inline |
| `netlify.toml` | Netlify config — publish dir, security headers, cache rules, SPA fallback |
| `.github/workflows/deploy.yml` | GitHub Actions CI/CD pipeline |
| `OWNER_GUIDE.md` | Non-technical maintenance manual (English) |
| `OWNER_GUIDE_BM.md` | Non-technical maintenance manual (Bahasa Melayu) |
| `SHEET_SETUP.md` | Step-by-step Google Sheet creation and connection guide |
| `DEPLOYMENT.md` | CI/CD pipeline setup and usage guide |
| `CLAUDE.md` | This file |

## CI/CD Pipeline

Automated deploy via GitHub Actions → Netlify. See `DEPLOYMENT.md` for full setup.

**Triggers:**
- `push` to `main` → production deploy (`--prod`)
- `pull_request` → draft preview deploy + URL posted as PR comment

**Jobs:**
1. `validate` — checks file exists, size, Sheet ID placeholder, HTML syntax
2. `deploy` — uses `nwtgck/actions-netlify@v3`; production vs. preview determined by trigger type

**Required GitHub secrets:** `NETLIFY_AUTH_TOKEN`, `NETLIFY_SITE_ID`, `SHEET_ID`

**Sheet ID masking:** `index.html` always contains the placeholder `YOUR_GOOGLE_SHEET_ID` in source. The deploy job injects the real value from the `SHEET_ID` secret via `sed` on the runner's ephemeral working copy — the repo is never modified and the ID never appears in git history.

**`netlify.toml`** sets security headers (CSP, X-Frame-Options, etc.) and disables caching on `index.html` so Google Sheet changes appear immediately on next page load.

## Deployment (manual fallback)

If the pipeline is not configured, the site can still be deployed manually: drag `index.html` to [app.netlify.com/drop](https://app.netlify.com/drop). No server or build step required.
