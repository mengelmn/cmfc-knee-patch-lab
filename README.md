# CMFC Knee Patch Lab

**Build good habits. Be prepared. Have fun. Do hard things.**

[Launch the Knee Patch Lab](https://mengelmn.github.io/cmfc-knee-patch-lab/)

## The inspiration

Even as one of the most accomplished veteran athletes on the Alpine World Cup circuit, Mikaela Shiffrin uses a simple handwritten checklist to help prepare for her day on the mountain.

No matter how experienced we become, preparation matters. Inspired by Mikaela’s approach, the Knee Patch Lab brings that concept to freestyle skiing, turning a traditional mogul knee patch into a personalized checklist and a place for motivational reminders.

The goal is to help young freestyle athletes develop consistent preparation habits while making their equipment a little more personal.

## Design your own knee patch

The Knee Patch Lab is a browser-based design tool built around the measured dimensions of a Rutt Mogul knee patch (9.5 × 8 inches). The default CMFC checklist is a starting point, not a requirement.

- Personalize your equipment checklist with one or two columns and blank write-in lines.
- Adjust fonts, text size, colors, spacing and bold vector checkboxes.
- Choose from three CMFC logo variants or upload your own.
- Add an optional italic motivational footer with independent font sizing.
- Preview a clean design or a technical drawing with snap locations and dimensions.
- Export SVG artwork, patch drawings or JSON settings.
- Save personal defaults locally in your browser.
- Use the responsive interface in light or dark mode.

No account, backend server or installation is required. Individual edits do not change the shared default design.

## Bring your design to life

Blank patches can be ordered directly from [Rutt Mogul](https://ruttmogul.com/product/mogul-knee-patch-colors/). Use your personalized design as inspiration or as a reference when creating your own handwritten checklist. Confirm fit and dimensions against your actual patch before using the artwork.

## Project notes

This application is for inspiration and personal use only. It is an independent CMFC initiative, not affiliated with or endorsed by Mikaela Shiffrin or Rutt Mogul, and is not a commercial product or ordering platform.

The existing repository license applies to the code; CMFC logos are club branding and are not granted a separate license here.

## Development

Serve the repository root using `python3 -m http.server 8000` and open `http://localhost:8000`. No build step or dependencies.

- `index.html`: page and default input values
- `css/style.css`: responsive light/dark styles
- `js/editor.js`: SVG renderer, settings and export logic
- `assets/`: supplied CMFC logo variants

## Publishing

GitHub Pages: deploy from `main` / `(root)` in Settings > Pages.

Public site: https://mengelmn.github.io/cmfc-knee-patch-lab/
