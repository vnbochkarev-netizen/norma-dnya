# Norma Dnya (Норма дня) — daily law card feed for Russian sole proprietors

A prototype web app in the format of Scroll the Bible, applied to Russian small-business law: a feed of 60 cards, one rule per swipe, tap for the full explanation, action steps, templates and penalties. Each card links to its official source (FNS, SFR, Roskomnadzor, ConsultantPlus) with a verification date.

> This is a plain-language summary of legal rules, **not legal advice**. Norms verified 31.12.2026.

## Contents

- `index.html` — the whole app (markup, styles, logic), no external libraries or network calls.
- `data.js` — 60 cards of the 60-day plan (Russian), days 1–30 fundamentals and 31–60: НДФЛ, benefits, ГПХ, marking, inspections, ККТ, 2027 changes.
- `manifest.json`, `sw.js`, icons — PWA: installable, works offline.
- `screens/` — mobile screenshots.
- `README.ru.md` — detailed description in Russian.

## Features

- Two-step onboarding: disclaimer + choice of tax regime (УСН, patent, NPD, ОСНО, АвтоУСН) — cards and deadlines relevant to it are highlighted.
- Feed: one question per card + one-line answer (serif typography, dark/gold theme), swipe/snap, card-type badges, "Read" button, bookmarks.
- Deadlines screen for 2027: dates with countdown (УСН declaration and advances, ЕФС-1, 3-НДФЛ, 1% contributions, fixed contributions), plus monthly 25th/28th ЕНП reminders.
- Card detail: text, step checklist, template with copy button, "What it costs" block, source link and verification date.
- Plan: 60-day grid, daily streak, counters.
- Dark/light theme, font size toggle, keyboard navigation on desktop, bottom tabs.
- Progress stored locally in `localStorage` (`norma-progress-v1`).

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8080
```

## PWA notes

The service worker caches the static assets (`norma-dnya-v1`). Bump `CACHE` in `sw.js` whenever `data.js` or `index.html` changes.

## Status

Prototype: no backend, no auth, no payments — by design for the MVP.
Next: Telegram channel funnel, more card packs (industry-specific), English version.
