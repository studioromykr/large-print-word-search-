# StudioRomyKR — Free Large Print Puzzles

Free, ad-free large print puzzles designed for relaxed daily play, for little ones, and for easy printing.
Everything is plain static HTML/CSS/JS: no external requests, no fonts, no trackers, no ads, no sign-up.

Live site: https://studioromykr.github.io/large-print-word-search-/

## Pages

| Page | URL | What it is |
| --- | --- | --- |
| Word Search | `/` (`index.html`) | Large print word search for seniors — 5 relaxing themes (`Cozy Tea`, `Garden`, `Calm Day`, `Bakery`, `Autumn`) + English/Korean toggle, big ceramic letter tiles, highlighter strokes, drag/tap input, synced hints, print preview. |
| Sudoku | `/sudoku.html` | Free large print sudoku — `6×6 Easy` warm-up + `9×9 Easy / Medium / Gentle Hard`, seeded Daily puzzle + endless New Puzzle (unique-solution generator), big number pad + keyboard, Notes, Undo, Hint, Check, text size A−/A+, show-mistakes toggle, autosave, clean black-and-white print sheet with optional answer key. |
| Kids Shapes | `/kids.html` | Free shaped word search for kids (ages 4–6) — the Heart, Star and House sample puzzles from *My First Shaped Word Search*: 100% lowercase letters, only `→` across and `↓` down, tap first/last letter or drag, glowing hints, confetti celebration, printable A4 sheet, English/Korean toggle. |

A shared three-button tab bar (`Word Search · Sudoku · Kids Shapes`) links the pages from the top of each one.

## Etsy links

- 100 Large Print Word Search (`Cozy Days`, 100 puzzles, $6.90): https://www.etsy.com/listing/4648122803
- My First Shaped Word Search (40 shaped puzzles + answer keys, ages 4–6, $3.90): https://www.etsy.com/listing/4652415611/shaped-word-search-ages-4-6-40-lowercase
- Shop: https://www.etsy.com/shop/StudioRomyKR

## SEO / hosting files

- `robots.txt` — allows everything, points to `sitemap.xml`
- `sitemap.xml` — `/`, `/sudoku.html`, `/kids.html`
- `.nojekyll` — serve files as-is on GitHub Pages
- Google Search Console HTML verification meta tag stays in `index.html`

## Notes for future edits

- Keep everything self-contained (inline CSS/JS, inline SVG favicon). No external CDN, web fonts, analytics or images.
- `index.html` word search localStorage keys (`sr_ws_*`) and puzzle data are untouched; sudoku uses `sr_sd_*` keys, kids uses `sr_kids_*` keys.
- Sudoku puzzles are deterministic from a seed: `sr_sd_v1_<level>` stores only the seed + your entries, and the engine (`<script id="sd-engine">`) regenerates the same grid and solution. Daily seed = `dailySeed(YYYY-MM-DD, level)`.
- Do not add real names, company names, or age-limiting words to page copy.
