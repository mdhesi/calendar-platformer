# Calendar Platformer

A 2D platformer where the map **is** a calendar. You run left-to-right through the
days of a year, and each month is a themed biome with its own hazard and look.
Built in vanilla JavaScript + HTML5 canvas — **no engine, no build step**.

## Play

**▶ [Play it in your browser](https://mdhesi.github.io/calendar-platformer/)** — no install, just click.

(Or open `index.html` locally in any modern browser.)

- **← / →** — run
- **Space / ↑** — jump
- Reach the gift on the month's last day to flip to the next month.

## Status

- **January** — ice/slippery friction, heavy snow, a snowman on Jan 5.
- **February** — early thaw (warmer sky, higher sun, thinning snow), a valentine
  heart on Feb 14.
- A physical **page-flip transition** between months, with a year that visibly
  changes as time passes (sky, sun, snow depth).

## How it's built

Everything lives in `index.html` (markup + inline game code). Key systems:

- **Game loop** — `requestAnimationFrame`, delta-time physics.
- **State machine** — `PLAYING → TRANSITION → PLAYING` drives the page-flip.
- **Data-driven months** — `MONTHS[]` holds each month's name, day count, palette
  (`theme`), and seasonal world state (`season`). Adding a month is data, not code.
- **Date props** — `DATE_PROPS[MONTH][day]` maps specific dates to themed props
  (snowman, heart, …). Adding `DECEMBER: { 25: "tree" }` is one line.

## Deploy (GitHub Pages)

Settings → Pages → Deploy from a branch → `main` / root. The game is static
files, so it runs as-is.
