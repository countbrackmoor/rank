# Changelog — Rank

Pairwise comparison prioritizer. Repo: `countbrackmoor/rank`.

---

## 2026-12-12 — Custom app icon

### Added
- **Custom icon** for the browser tab and the iPhone Home Screen: lime ranked bars with a #1 marker, the hub card motif (it had no icon before). Files: `icons/icon.svg` (source), `icons/apple-touch-icon.png` (180), `icons/icon-192.png`, `icons/icon-512.png`. `index.html` links `icons/icon.svg` and `icons/apple-touch-icon.png`.

### Notes
- iOS takes the Home Screen icon only when the shortcut is added. If one already exists, remove it and add it again.

## 2026-08-06 — Clear button on entry screen

### Added
- **Clear** button next to "Rank them →" on the list-entry screen — empties the textarea instantly, no confirmation needed since nothing has been ranked yet
- New `.entry-row` / `.btn-clear` styles matching the ghost-button language

---

## 2026-08-06 — Reset button during comparison

### Added
- **Reset** button in the compare phase header, next to "Which matters more?" — lets users abandon an in-progress ranking without finishing all comparisons or reloading the page
- Confirmation prompt (`window.confirm`) before reset fires from mid-comparison, since in-progress standings would otherwise be lost silently
- New `.cmp-hd` / `.btn-reset` styles matching the existing ghost-button language (transparent bg, `#222` border, lime `#c8f72a` hover)

### Notes
- Results-phase "Start over" button (`handleReset()`) is unchanged; the new button calls a wrapping `handleResetConfirm()` that gates the same reset logic behind a confirmation dialog

---

## 2026-06-21 — Changelog established

### Added
- This CHANGELOG.md, reconstructed from past work sessions
- Project rule: future changes to this module must be logged here in the same session they're made

---

## 2026-06-13 — Export functionality

### Added
- **Copy list** button on results phase — copies ranked items to clipboard
- **Export CSV** button — downloads `rank-results.csv` with proper quoting (handles commas and embedded quotes in item names)
- **Include metrics** checkbox above the action row — unchecked by default, DM Mono styling, lime green when checked
  - With metrics on: copy output is tab-separated `Rank\tItem\tWins`; CSV columns are `Rank,Item,Wins`
  - With metrics off: items only (copy) or single `Item` column (CSV)
- Both buttons flash green "✓" on success

---

## 2026-06-13 — Initial integration into gorgon.live

### Added
- `nav.js` integration via `../nav.js` script tag with `onerror="void 0"` silent fail
- `README.md` covering algorithm, features, usage, file table, and stack

### Changed
- All dark-on-black font colors lifted for readability against the black background:
  - `#2e2a26` / `#302c28` → `#5e5a54`
  - `#3a3530` → `#6a6460`
  - `#4a4238` → `#7a7268`
  - `#5a5248` → `#8a847a`
- Lime green `#c8f72a` accent and `#eae4d4` foreground text preserved

---

## Earlier — Initial tool (baseline)

Tool existed prior to integration. Established before this log:

- Single-file `index.html` (HTML + CSS + JS)
- Three-phase flow: list entry → pairwise comparison → results
- Every unique pair compared exactly once (`n(n-1)/2` total)
- Live progress bar and live standings table during comparisons
- Tie handling for items with equal win counts
- Edit & restart (preserves list) and full wipe options
- Barlow Condensed, Karla, DM Mono via Google Fonts CDN
- No backend, no accounts, no data leaves the browser

No reliable record of the initial build's date.
