# baykusgrup.com

Static corporate website for Baykus Group. The pages are hand-maintained HTML with a
static export of WordPress-era assets (`wp-content/`) — there is no PHP or CMS at runtime.

## Tech stack
- Static HTML pages: `index.html`, `portfolio/`, `portfolio-item/`, `contact/`, `404.html`
- `assets/` and `wp-content/` — images/themes exported from the previous WordPress site
- `CNAME` → custom-domain hosting (GitHub Pages style)

## Prerequisites
None — any static file host.

## Local development
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Configuration
Adjust `CNAME` to change the served domain. No credentials or environment variables are used.

## Build & deploy
No build step: commit changes and deploy the folder contents to the web root.
