# AGENTS.md

Operational guidelines and conventions for AI coding agents working in `jamesbspencer.github.io`.

## Repository Overview

Personal static GitHub Pages site for James Spencer, published at [jamesbspencer.github.io](https://jamesbspencer.github.io/).

- **Publishing source**: GitHub Pages (`legacy` build) serving directly from `/docs` on branch `main`.
- **No build step**: Pure static HTML, CSS, and vanilla JavaScript. Do not introduce bundlers, package managers, frameworks, or generated build directories unless explicitly requested.

## Structure

- `docs/index.html` — Semantic HTML layout (header, hero, featured projects grid, recent writing, areas of focus, footer).
- `docs/blog/` — Standalone static blog post pages sharing `../styles.css` and `../script.js`.
- `docs/styles.css` — CSS custom properties for dark/light themes, responsive grid, focus rings, and `prefers-reduced-motion` support.
- `docs/script.js` — Vanilla JS (ES5-compatible) for theme persistence (`localStorage` + `prefers-color-scheme`), category filtering, and dynamic footer year.
- `docs/favicon.svg` — Inline SVG monogram favicon.
- `README.md` — Repository overview, structure, features, and local preview instructions.
- `AGENTS.md` — Agent conventions and verification checklist (this file).

## Local Preview & Verification

Serve locally using Python's built-in HTTP server:

```bash
python3 -m http.server 8000 --directory docs
```

Before finishing changes, verify:
1. All relative `href`/`src` references in `docs/index.html` resolve to existing files in `docs/`.
2. All relative links in `README.md` and `AGENTS.md` resolve cleanly.
3. No syntax errors in `docs/script.js` (e.g. `node --check docs/script.js` when Node is available).
4. `git status` and `git diff` contain no unintended files, secrets, or personal/private data.

## Design & Engineering Invariants

- **Zero external dependencies**: Keep the site 100% self-contained. Do not add external font services, CDNs, analytics, or tracking scripts.
- **Public-only data**: Only include information intended to be public on GitHub. Never commit private IPs, credentials, tokens, local filesystem paths, or private contact details.
- **Theme parity**: Any new UI component must style cleanly under both `html[data-theme="dark"]` and `html[data-theme="light"]` using CSS variables in `docs/styles.css`.
- **Accessibility**: Maintain semantic landmarks, keyboard `:focus-visible` outlines, descriptive `aria-label`/`aria-pressed` attributes on interactive controls, and `prefers-reduced-motion` compatibility.
- **Synchronized docs**: Keep `README.md` and `AGENTS.md` in sync whenever files, sections, or publishing conventions change.

## Git & Deployment

- Changes pushed to `main` under `docs/` are automatically published by GitHub Pages.
- Do not commit or push unless explicitly requested by the user.
