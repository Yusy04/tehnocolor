# Tehnocolor — Rebrand & Redesign

A rebrand and homepage redesign concept for Tehnocolor, exported as a self-contained
static site (DesignCode export).

## Live site

Once GitHub Pages is enabled, the site is served at:

**https://yusy04.github.io/tehnocolor/**

## Structure

| Path | Description |
| --- | --- |
| `index.html` | Homepage entry point (served by GitHub Pages) |
| `Tehnocolor Homepage.dc.html` | Original DesignCode export (same content as `index.html`) |
| `support.js` | DesignCode runtime; loads React from a CDN and hydrates the page |
| `uploads/` | Image assets referenced by the page |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (skip Jekyll processing) |

## Running locally

No build step required — it's a static site. Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

> Opening `index.html` directly via `file://` may block the CDN/React runtime in some
> browsers, so prefer serving over HTTP.
