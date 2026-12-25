# repaklab.app

The public website for Repak Lab: plain static HTML and CSS with no build step, served by GitHub Pages from the `main` branch root.

- `index.html`: the single page (why, tour, features, scanners, download, FAQ). The JSON-LD in its head repeats the FAQ word for word: change both together.
- `404.html`, `robots.txt`, `sitemap.xml` (bump `lastmod` when the page changes).
- `assets/site.css`: the app's "Darkroom" look; the colours are the app's theme tokens.
- `assets/fonts/`: IBM Plex Sans and Mono as Latin-subset WOFF2 (`pyftsubset --flavor=woff2`; SIL Open Font License, `OFL.txt`).
- `assets/reel/`: the hero film strip's photos, 480 x 320 WebP, our own scans with Repak Lab (each frame's hover caption is in `index.html`). `assets/shots/foodtruck*`: the Example section's frame, 1800 x 1200 WebP plus the full 3000 x 2000 export.
- `assets/og.jpg`: the 1200 x 630 link preview; `favicon-48.png`, `apple-touch-icon.png` from the app icon.
- `CNAME`: the custom domain for GitHub Pages.
Preview locally: `python -m http.server 8000` in this folder, then open http://localhost:8000.

## Domain

repaklab.app is on the HSTS preload list (`.app`), so it is served only over HTTPS: tick "Enforce HTTPS" in the Pages settings once the certificate is issued.

DNS at the registrar:

- Apex `repaklab.app`: A records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (and AAAA `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`).
- `www`: CNAME to `repaklab.github.io`.
