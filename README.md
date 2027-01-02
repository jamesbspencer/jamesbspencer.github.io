# James Spencer's Personal GitHub Page

Source for [jamesbspencer.github.io](https://jamesbspencer.github.io/), published directly from the `docs/` directory via GitHub Pages.

## Structure

- [`docs/index.html`](docs/index.html) — Semantic HTML layout with hero, featured projects, recent writing, and focus areas.
- [`docs/blog/recent-activity-2026-12.html`](docs/blog/recent-activity-2026-12.html) — Engineering activity log post (November–December 2026).
- [`docs/resume.html`](docs/resume.html) — Public resume page.
- [`docs/styles.css`](docs/styles.css) — Responsive CSS with dark/light theme variables and zero external font or CDN dependencies.
- [`docs/script.js`](docs/script.js) — Theme toggle (`localStorage` + `prefers-color-scheme`), project category filters, and dynamic footer year.
- [`docs/favicon.svg`](docs/favicon.svg) — Inline vector favicon.
- [`AGENTS.md`](AGENTS.md) — Guidelines and verification checklist for AI coding agents.

## Features

- **Zero external dependencies**: Pure static HTML, CSS, and vanilla JavaScript — no build step, trackers, or external CDNs.
- **Dark & light themes**: Respects system preference on first visit and persists manual toggles in `localStorage`.
- **Interactive project filtering**: Filter featured public repositories by category (`All`, `AI & Agents`, `Infrastructure`, `Tools`).
- **Accessible & responsive**: Skip link, keyboard focus rings, ARIA states, and `prefers-reduced-motion` support.

## Local Preview

```bash
python3 -m http.server 8000 --directory docs
```

Then open `http://localhost:8000` in a browser.
