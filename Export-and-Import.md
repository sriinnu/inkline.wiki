# Export and import

Inkline writes one self-contained HTML file per diagram. From there you can export it to other formats, or go the other way and redraw an existing diagram or source file in the Inkline style.

## Export

`/inkline:export-diagram <file.html>` writes `.svg` and `.png` next to the source by default. Flags add more formats:

| Flag | Output | Needs |
|---|---|---|
| *(none)*, `--svg-only`, `--png-only`, `--scale=1\|2\|3` | SVG and/or PNG | PNG needs Playwright |
| `--pdf` | Vector PDF page the size of the diagram, fonts embedded | Playwright |
| `--pptx[=deck.pptx]` | PowerPoint deck, one fitted slide per diagram, title in the notes, alt text set | Python only |
| `--carousel[=preset]` | PNG slides plus one PDF for social posts. See [Creators and social](Creators-and-Social) | Playwright |
| `--mermaid[=file.mmd]` | Editable Mermaid: a `flowchart` with subgraphs, or a `sequenceDiagram` | Python only |
| `--drawio[=file.drawio]` | Editable draw.io file that keeps Inkline's layout, colors and fonts | Python only |
| `--embed=<site>` | Paste-ready embed code for `github`, `mkdocs`, `docusaurus`, `starlight`, `astro`, `vitepress`, `notion`, `confluence` | Python only |
| `--registry` | `<name>.registry.json`, a metadata sidecar of every block | Python only |

An auto-theme diagram exports as one SVG that follows the viewer's light or dark setting. PNG and PDF capture one palette: light by default, dark on request.

The Mermaid and draw.io exports list everything they drop (`not exported:` lines). Charts, timelines and maps have no node-and-connector structure, so they export as images only.

Playwright is only needed for PNG, PDF and carousel. Inkline never installs it for you:

```bash
pip install playwright
python -m playwright install chromium
```

## Import: redraw what you already have

Every importer reads the source as **inert data**. Nothing is executed, rendered, fetched or included, and every line an importer does not model goes to a fidelity ledger, so you can see what was left out.

| Command | Reads | Becomes |
|---|---|---|
| `/inkline:import-mermaid` | flowchart, sequence, state (`stateDiagram` and `-v2`), ER, gantt, class, quadrant, timeline, journey, kanban, sankey, treemap, radar, xychart, mindmap, C4, architecture-beta, pie, gitGraph | the matching type |
| `/inkline:import-drawio` | `.drawio` files (`--page`) | architecture, flowchart and others |
| `/inkline:import-excalidraw` | `.excalidraw` boards | architecture, flowchart and others |
| `/inkline:import-tldraw` | `.tldr` (tldraw v2+), frames as containers | architecture, flowchart and others |
| `/inkline:import-visio` | `.vsdx`, with caps on size and compression; `.vsd` is refused | architecture, flowchart and others |
| `/inkline:import-plantuml` | `@startuml` sequence, class, component, use case, state, activity, C4-PlantUML; mind maps and WBS | the matching type |
| `/inkline:import-dot` | Graphviz `graph` / `digraph`, clusters as containers | dependency, architecture |
| `/inkline:import-structurizr` | Structurizr DSL and workspace JSON, one diagram per view | architecture, deployment, sequence |
| `/inkline:import-bpmn` | BPMN 2.0 XML, pools and lanes | swimlane or flowchart |
| `/inkline:import-infra` | Docker Compose, Kubernetes, Terraform, CloudFormation | deployment, architecture or dependency |
| `/inkline:import-schema` | SQL DDL (PostgreSQL, MySQL, SQLite), Prisma, dbt lineage | database schema, ER, data flow, medallion |
| `/inkline:import-ci` | GitHub Actions workflows | dependency or flowchart |
| `/inkline:import-api` | OpenAPI 3.x, Swagger 2.0, AsyncAPI 2/3 (`--view sequence` for a call flow) | architecture, dependency, data flow or sequence |
| `/inkline:from-repo [path] [focus]` | A whole repository | an overview plus detail diagrams, each hop marked verified, documented or inferred |

The infrastructure, schema and CI importers never open `.env*`, key files, `*.tfstate*`, `*.tfvars` or `profiles.yml`, and they redact or mask values that look like secrets. Edges are marked `verified` when the source declares them and `inferred` when Inkline guessed them.

## Compare two versions

`/inkline:diff` compares two Inkline files, two import sources, or two git revisions (`--git REV:PATH`). It draws an architecture-delta diagram with a ledger of what was added, removed, changed, moved and rewired.

<img src="images/architecture-delta.png" width="720" alt="Architecture delta example: before and after topologies with a changes ledger">

## Other agents

Pi and ribhu use their own command names (`/export-diagram`, `/inkline-export`, and so on). In Codex, OpenCode and other skill-only agents, ask in plain language, for example *"export docs/arch.html to svg, png and pdf"*.

The full procedures and output spec are in `skills/inkline/references/export.md`, `import-*.md` and `output-spec.md`.
