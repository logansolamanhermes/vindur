# VINDUR® Brand Identity Guidelines

Static documentation framework for the VINDUR® identity system — plain HTML, CSS and Markdown. No framework, no bundler, no build step required to view it.

Live: https://logansolamanhermes.github.io/vindur/

## Skin

VINDUR® is skinned from its own doctrine, not from a shared shell: Gale Grey #4B5563, Cloud White #F3F4F6, Neon Cyan #06B6D4, aerodynamic wind-line portal, HEADWIND..

Cloud-white ground, gale-grey ink, neon-cyan signal. Italic Archivo display, wind-line portal, reflective-hem language, ridge-running telemetry.

## Structure

```
index.html              00 Overview & Contents
01-brand-mission.html   01 Brand Mission & Behavior
02-logo-windline.html   02 Logo & The Wind-Line Portal
03-graphic-ingredients.html  03 Graphic Ingredients
04-typography.html      04 Typography & Hierarchy
05-color-volume.html    05 Color & Brand Volume
06-photography.html     06 Photography & Art Direction
07-motion-broadcast.html 07 Motion & Broadcast
08-apparel-labeling.html 08 Apparel & Labeling
09-digital-social.html  09 Digital, Social & Co-Branding
10-factory-sourcing.html  Module 2 · Factory Sourcing Matrix
11-launch-budget.html     Module 3 · Launch Budget & Financial Projection
12-gtm-roadmap.html       Module 4 · Go-To-Market Roadmap

content/                Markdown — the source of truth
  _config.json          title, mantra, nav order, groups, links
  _search.json          generated search index
assets/css/vindur.css     design tokens + layout (brand skin)
assets/js/vindur.js       theme, drawer, search, TOC highlight (content is baked in at build time; no runtime renderer)
assets/img/             drop artwork here — slots pick it up automatically
tools/build_pages.py    renders content/*.md into pure static .html pages (no runtime fetch)
tools/build_search.py   regenerates content/_search.json
```

## Adding or editing a page

1. Edit or add `content/<slug>.md`.
2. Register it in `content/_config.json` under `nav` (`num`, `title`, `slug`, `href`, `group`).
3. Run `python3 tools/build_search.py` so the ⌘K index includes it, then `python3 tools/build_pages.py`.

## Deployment

`.github/workflows/deploy.yml` publishes to GitHub Pages on every push to `main` (Source: GitHub Actions). `.nojekyll` is present so the legacy Jekyll deployment cannot drop underscore-prefixed files.
