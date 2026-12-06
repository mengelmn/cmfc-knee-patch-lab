# CMFC Knee Patch Lab

A browser-based, client-side knee patch checklist editor for freestyle skiing. Designed for inspiration and personal use only; no affiliation or endorsement by Mikaela Shiffrin or Rutt Mogul.

## Use
Open the GitHub Pages site, customize the checklist, and export SVG artwork or JSON settings. Personal settings stay in your browser unless you export them. No account or server is needed.

## Development
Serve the repository root using `python3 -m http.server 8000` and open `http://localhost:8000`. No build step or dependencies.

- `index.html`: page and default input values
- `css/style.css`: responsive light/dark styles
- `js/editor.js`: SVG renderer, settings, and export logic
- `assets/`: supplied CMFC logo variants

## Publishing
Enable GitHub Pages in Settings > Pages, deploy from `main` / `(root)`. The expected URL is https://mengelmn.github.io/cmfc-knee-patch-lab/.

The existing repository license applies to code; CMFC logos are club branding and not granted a separate license here.

Blank patches: https://ruttmogul.com/product/mogul-knee-patch-colors/
