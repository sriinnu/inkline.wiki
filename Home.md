# Inkline wiki

**Inkline draws diagrams in one confident line.** Describe a diagram in plain language and get one self-contained HTML file with inline SVG, in a single editorial house style. Export it to SVG, PNG, PDF, PowerPoint, Mermaid, draw.io or a social carousel.

<img src="images/architecture.png" width="720" alt="Architecture diagram example: reader requests moving through Cloudflare to an Astro origin, MDX bundle and content CMS">

Works with Claude Code, Codex, Pi, OpenChamber / OpenCode, ribhu, Kiro, Qwen Code, Cline and every agent that reads `~/.agents/skills`. The repo is private, so you need GitHub access to `sriinnu/inkline`.

## Try it

```text
Draw an architecture diagram of this repo: services, data stores, and how requests flow.
Make a sequence diagram of the login flow, from browser to Keycloak to the API.
Threat model of our checkout service, with trust boundaries.
OKR tree for Q1: one objective, three key results.
Redraw docs/flow.mmd as an Inkline diagram.
```

## Start here

- [Install](Install): set up Inkline for your agent with one command.
- [Gallery](Gallery): an example of every type, light and dark.
- [Diagram types](Diagram-Types): all 58 visual types, when to use each, with images.
- [Semantic patterns](Semantic-Patterns): 35 patterns such as threat models, roadmaps, agent permissions and safety cases.
- [Export and import](Export-and-Import): export formats, 13 importers, and diagram diffs.
- [Creators and social](Creators-and-Social): social and video presets, carousels.
- [Accessibility](Accessibility): generated alt text and text equivalents.
- [Brand profiles](Brand-Profiles): keep a house style per client or project.
- [Troubleshooting](Troubleshooting): what the doctor checks and how to fix each failure.
- [Contributing](Contributing): the checks to run and the rules to follow.
- [Architecture decisions](Architecture-Decisions): why things are the way they are.

## Source of truth

The wiki describes Inkline 1.5.0 plus the unreleased work on `main`. When it and the repo disagree, the repo wins:

- Getting started guide: `docs/getting-started.md`
- Changelog: `CHANGELOG.md`
- Skill router: `skills/inkline/SKILL.md`
