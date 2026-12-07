# NEURA AI — Vesper-inspired visual redesign

This update is a visual layer over the existing NEURA AI website. Existing sections, article copy, source links, RSS feed behavior, search, filters, saved articles, newsletter form behavior, navigation anchors, and the animated day/night control are retained.

## Run locally
Open `index.html` in a browser. For best results, serve this folder with a local static server.

## Files
- `index.html` — existing page structure, with a canvas added to the existing hero visual
- `styles.css` — existing responsive styles plus Vesper-inspired cinematic visual overrides and optional RTL selectors
- `main.js` — existing site behavior plus a dependency-free 3D-projected particle sphere in the hero

## Publish on GitHub Pages
Upload the contents of this folder to a GitHub repository, then enable GitHub Pages from the repository Settings.

## Notes
The hero particle sphere is drawn with the Canvas 2D API using 3D projection; it does not require Three.js or a build step. It responds subtly to pointer movement on desktop and respects `prefers-reduced-motion`.
