# Norma Dnya (Норма дня) — what a Russian sole proprietor must do and by when

A web app (PWA) for Russian sole proprietors (ИП): it answers "what do I have to do now and by which date" for taxes and paperwork — deadlines built for your profile, a short explanation of each rule, action steps, templates and penalties. Built after an audit that said a card-feed format alone is not enough: the product now starts from the user's own obligations.

> Plain-language summary of legal rules, **not legal advice**. Norms verified 31.12.2026.

Live: https://vnbochkarev-netizen.github.io/norma-dnya/

## Contents

- `index.html` — the whole app (markup, styles, logic), no external libraries or network calls.
- `data.js` — 60 cards (RU): question + one-line answer + full explanation, steps, templates, penalties, source link and verification date.
- `manifest.json`, `sw.js`, icons — PWA: installable, offline (cache `norma-dnya-v4`).
- `screens/` — mobile screenshots.
- `README.ru.md` — Russian description.

## Screens

1. **Сегодня (Today)** — profile line (regime, staff), the nearest obligation with a countdown, "Как выполнить" (opens the explanation + steps) and "В календарь" (.ics export), then the next obligations and monthly ЕНП reminders.
2. **Лента (Feed)** — card feed: big question, one-line answer, tap for the explanation. For УСН "income" without staff the feed opens in pilot mode: 15 curated cards, toggle to all 60.
3. **Сроки (Deadlines)** — full deadline list for the profile, 60-card progress grid, streak, bookmarks.
4. **Ещё (More)** — profile editor (6 regimes × staff yes/no), disclaimer, sources, reset.

## How deadlines are computed

Rules live in `obligations()` in `index.html`: annual dates (declaration 25.04 shifted off weekends, advances 28.04 / 28.07 / 28.10, 1% contributions 01.07, fixed contributions 28.12, 3-НДФЛ 30.04, НДФЛ 15.07, ЕФС-1 25.01) filtered by the chosen regime and staff flag, plus monthly 25th / 28th ЕНП reminders. Every obligation opens its card; `.ics` export adds a one-day-before reminder.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8080
```

## Status

Prototype: no backend, auth or payments. Content is a pilot: 15 cards scoped to УСН "income" without staff; the rest of the 60-card set is available but not yet reviewed by a practising tax specialist.
Next: Telegram channel funnel with a paid pilot offer (490 ₽ test price), expert review of the 15 pilot cards.
