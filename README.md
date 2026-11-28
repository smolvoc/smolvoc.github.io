# smolvoc.github.io
Smolvoc's cozy website!

A plain static site (no build step) served by GitHub Pages.

- `index.html` – the home page. Sections, in order: hero, **Voocado** (`#voocado`), Games, News, About.
- `404.html` – shown for missing pages
- `assets/css`, `assets/js`, `assets/img` – styles, script and pictures (`assets/img/voocado/` holds the pack covers)
- `.nojekyll` – tells GitHub Pages to serve the files as-is
- `CHANGELOG.md` – what changed and why

## Voocado section
Voocado is the studio's Unity Asset Store publisher name. The store listings point to
`https://smolvoc.github.io/#voocado` for support, so keep that anchor and the `#support` block working.
Each pack is one `<article class="pack">` card. While a pack is in review it has an "In review · coming soon" badge
and no store link; add the store link only once the pack is live.

## Hidden sections
The Smols cast, the Art styles section and the earlier game cards are still in `index.html` but hidden with the
`hidden` attribute. To show one again, remove `hidden` and add its link back to the menu.

## Preview locally
```
python -m http.server 8765
```
Then open http://localhost:8765.

## Publishing
Push to `main`. In the repo on GitHub, **Settings → Pages → Build and deployment**:
Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`.
