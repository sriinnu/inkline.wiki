# Export and import

| Command | What it does |
|---|---|
| `/inkline:export-diagram <file.html>` | Export a diagram to `.svg` and/or `.png` |
| `/inkline:import-mermaid` | Redraw Mermaid source: flowchart, sequence, state, ER, gantt, class and quadrant diagrams |
| `/inkline:import-drawio` | Redraw a `.drawio` file |
| `/inkline:import-excalidraw` | Redraw an `.excalidraw` board |
| `/inkline:from-repo [path] [focus]` | Map a repository and draw an overview plus detail set |

SVG export needs only Python 3.10+. An auto-theme diagram exports as one SVG that follows the viewer's light or dark setting. PNG is a raster, so it captures one palette: light by default, or dark when you ask for it. PNG export needs Playwright and Chromium:

```bash
pip install playwright
python -m playwright install chromium
```

Import rules and the output spec live in `skills/inkline/references/import-*.md` and `output-spec.md`.
