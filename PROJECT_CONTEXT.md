# alexchui252 Quarto Website Context

## Tech Stack & Repo
- **Repo:** `alexchui252/alexchui252` (GitHub Pages user site, deployed from `gh-pages` branch)
- **Stack:** Quarto, Bootswatch Sketchy theme + custom `styles.css`, Python (Plotly dashboards), Git
- **Blog structure:** Directory-based blog via `listing: contents: posts` in `blog.qmd`. Each post lives in `posts/<folder>/index.qmd`.
- **Publishing:** Uses `gh-pages` branch. Needs `.github/workflows/publish.yml` (or manual `quarto publish gh-pages`) so pushes to `main` rebuild the live site.

## Key Files
- `_quarto.yml` — site configuration; injects `iframe-scale.html` via `format: html: include-after-body: iframe-scale.html`
- `iframe-scale.html` — centralized JS that scales and centers `.iframe-scale-wrapper iframe` elements based on `embed-width` / `embed-height` `<meta>` tags
- `styles.css` — Sketchy theme overrides and `.iframe-scale-wrapper` styles
- `build_race_dashboard.py` — generates standalone Plotly `scattermap` race dashboard HTML files

## Current Open Issues
1. **Iframes stuck at default 300x150 size:** Both the Thyroid Panel and Jersey City Training Block dashboards render at 300x150, meaning `iframe-scale.html` is either not loading via `include-after-body`, failing with a JS console error, or missing matching `.iframe-scale-wrapper` classes.
2. **Existing dashboard HTMLs need regeneration:** After fixing `build_race_dashboard.py` (`symbol: "circle"` and `textfont.family: "Open Sans Regular"` on `startEndTrace` to eliminate the `-15.svg` CORS error and `Inter,sans-serif` 404), existing `.html` dashboards must be re-run manually to pick up the changes.
3. **Tooltip styling (optional):** Using bracketed spans (`[term]{.tip data-tooltip="..."}`) with CSS `.tip` in `styles.css` for instant hover tooltips in posts.
