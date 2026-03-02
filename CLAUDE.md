# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Two distinct concerns live side-by-side:

1. **Static portfolio website** — `index.html`, `writing.html`, `styles.css`, `script.js`, `articles.js`
2. **Modal API endpoints for n8n** — `modal_app.py` (and any sibling files like `scraper.py`, `ai_tasks.py`)

There is no build step. Open `index.html` directly in a browser to preview the site.

---

## Portfolio site

### File roles

| File | Purpose |
|------|---------|
| `index.html` | Single-page portfolio (hero, about, work accordion, writing preview, philosophy, contact) |
| `writing.html` | Full writing archive with JS-rendered cards, filter buttons, and pagination |
| `styles.css` | All styles — HSL CSS custom properties at the top define the design tokens |
| `script.js` | Accordion (single-open), mobile nav toggle, scroll-spy active link |
| `articles.js` | Single source of truth for all writing cards — shared by `index.html` and `writing.html` |
| `photo.jpg` | Hero portrait image |

### Design system

- Design tokens are HSL CSS custom properties declared at `:root` in `styles.css` — change colors there, not inline.
- Neo-brutalism conventions: `border-radius: 0`, `border: 2px solid black`, `box-shadow: 3px 3px 0 black` on buttons.
- Primary accent: electric blue. Primary button (`.btn-primary`) uses pastel blue `hsl(231 80% 87%)` with black text.
- Layout: `.container` max-width with horizontal padding. Hero uses CSS Grid (`1.2fr 0.8fr`).

### Adding a writing article

Edit `articles.js` only — add an object at the **top** of the `ARTICLES` array (most recent first). Both pages pick it up automatically.

```js
{
  publication: 'Forbes',          // or 'Payments Dive'
  date: 'Mar 1, 2026',
  dateSort: 20260301,
  title: 'Article Title',
  excerpt: 'One or two sentence summary.',
  url: 'https://...',
}
```

The writing section on `index.html` shows the first 4 entries. `writing.html` shows all with pagination (9 per page) and filter buttons. Filter buttons are hardcoded in `writing.html` — add a new `<button data-filter="Publication Name">` if a new publication is introduced.

---

## Modal API endpoints (n8n)

See `.claude/CLAUDE.md` for the full rules index. Key points:

- All endpoints live in `modal_app.py` (or focused sibling files for large sets of functions).
- Every endpoint **must** call `_require_auth(authorization)` before any logic.
- Modal secrets in use: `anthropic-api-key`, `API_AUTH_TOKEN`.
- Copy the `_require_auth` helper from `modal_app.py` — do not inline the auth check.

### Common commands

```bash
modal deploy modal_app.py                              # deploy all endpoints
modal run modal_app.py::hello --data '{"name":"test"}' # test a single function locally
modal secret list                                      # verify secrets exist
modal app list                                         # list deployed apps
```

### New endpoint checklist

1. Add function to `modal_app.py` (or a new sibling file).
2. Add required pip packages to the image via `.pip_install(...)`.
3. Reference required secrets in `@app.function(secrets=[...])`.
4. Call `_require_auth(authorization)` as the first line of the function body.
5. Deploy and return: endpoint URL + Bearer token + ready-to-paste cURL + n8n HTTP Request node config.

### After deployment — always return

```
POST https://<profile>--<app>-<function>.modal.run
Authorization: Bearer <token>

curl -X POST "<url>" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"key": "value"}'
```
