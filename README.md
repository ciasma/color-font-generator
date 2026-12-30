# Random Aesthetic Generator

A lightweight, zero-dependency static web app that generates cohesive color palettes and Google Font pairings—complete with live previews, inline WCAG 2.1 contrast checking, favorites persistence, and CSS/JSON export.

## Features

- **Cohesive Color Palettes:** Generates 4–6 color swatches with one-click HEX copy-to-clipboard.
- **Dynamic Font Pairings:** Curated heading/body pairs from Google Fonts, lazy-loaded on demand and applied to a live preview (heading, subhead, paragraph, and sample button).
- **Curated Defaults:** Starts with **Minimal** applied, plus quick presets for **Playful** and **Bold** so the page never loads empty.
- **Inline WCAG 2.1 Contrast Checker:** Computes each swatch's contrast ratio against pure white (`#FFFFFF`) and pure black (`#000000`) and displays screen-reader-friendly AA normal-text (4.5:1) pass/fail badges.
- **Favorites (LocalStorage):** Save, list, re-apply, and delete favorite palette + font combinations.
- **Export Options:**
  - **CSS Variables:** Copies `:root` custom properties (`--color-1..n`, `--font-heading`, `--font-body`).
  - **JSON:** Downloads or copies `{ "palette": [...], "fonts": { "heading": "...", "body": "..." } }`.
- **Light / Dark UI Mode:** Toggles the app chrome theme (persisted in `localStorage`) without altering the generated palette or preview background.
- **Accessible & Responsive:** Semantic HTML landmarks, keyboard navigation with visible focus rings, `prefers-reduced-motion` support, and responsive layout down to `320px`.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` | Shuffle palette and font pairing |
| `S` | Save current combination to Favorites |
| `C` | Copy CSS variables to clipboard |

## Project Structure

```text
.
├── index.html   # Complete static app (markup, embedded CSS, and vanilla JS)
├── favicon.png  # Site favicon (referenced in <head>)
└── README.md    # Project documentation