# Glaze Kitchen

Mix a pottery glaze recipe by weight, see its chemistry as a unity formula and preview how it might look on a tile.

**Live site:** https://vadym-rogynskyi.github.io/glaze-kitchen/

![Screenshot of Glaze Kitchen](cover.jpg)

## What it does

- Twelve raw materials with oxide analysis built in
- Live unity molecular formula with silica to alumina ratio
- Stull-style chart that predicts matte, satin, gloss or crazed
- Batch scaling with a printable weigh-out sheet
- Colorants with oxidation and reduction preview

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
