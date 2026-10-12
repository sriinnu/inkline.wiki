# Diagram types

Inkline has 44 visual types. Ask for one in plain language and the skill routes to it. This page is generated from `skills/inkline/references/catalog.json`, so it always matches the router.

| Type | Id | Use it when |
|---|---|---|
| [Architecture](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-architecture.md) | `architecture` | Components + connections in one system snapshot |
| [Architecture delta](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-architecture-delta.md) | `architecture-delta` | Structural change between Before / After topologies, with a Changes ledger |
| [IT current-state](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-it-state.md) | `it-state` | Legacy IT landscape by phase or department; the before picture |
| [Flowchart](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-flowchart.md) | `flowchart` | Decision logic with branches |
| [Sequence](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-sequence.md) | `sequence` | Time-ordered messages between actors |
| [State machine](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-state.md) | `state` | States + transitions + guards |
| [ER / data model](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-er.md) | `er` | Entities + fields + relationships (conceptual/logical) |
| [Timeline](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-timeline.md) | `timeline` | Events positioned in time |
| [Swimlane](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-swimlane.md) | `swimlane` | Cross-functional process with handoffs |
| [Quadrant](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-quadrant.md) | `quadrant` | Two-axis positioning / prioritization |
| [Radar / Spider](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-radar.md) | `radar` | Multiple entities scored across 3–5 quantitative criteria |
| [Polar chart](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-polar.md) | `polar` | One series across cyclic categories; angle = category, radius = magnitude |
| [Loop](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-loop.md) | `loop` | Reinforcing cycle; the last step feeds the first |
| [Nested](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-nested.md) | `nested` | Hierarchy through containment / scope |
| [Tree](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-tree.md) | `tree` | Parent → children relationships |
| [Org chart](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-org-chart.md) | `org-chart` | Human/agent/team ownership, reporting, routing, escalation |
| [Layer stack](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-layers.md) | `layers` | Stacked abstraction levels |
| [Exploded axonometric](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-exploded.md) | `exploded` | Parts of one object pulled apart along one axis: teardown, assembly order |
| [Axonometric plan](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-axonometric-plan.md) | `axonometric-plan` | One floor or site seen from above at an angle |
| [Venn](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-venn.md) | `venn` | Overlap between sets |
| [Pyramid / funnel](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-pyramid.md) | `pyramid` | Ranked hierarchy or conversion drop-off |
| [Bar chart](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-bar.md) | `bar` | Quantitative comparison across categories |
| [Waterfall](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-waterfall.md) | `waterfall` | A start total bridged to an end total by signed contributions |
| [Treemap](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-treemap.md) | `treemap` | Part-of-whole where relative sizes are the story |
| [Heatmap](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-heatmap.md) | `heatmap` | Cross-tabulated data; fill encodes value per cell |
| [Line chart](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-line.md) | `line` | Trends over time; slopegraph, ridgeline, streamgraph, bump variants |
| [Gantt](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-gantt.md) | `gantt` | Tasks and phases on a timeline |
| [Scatter plot](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-scatter.md) | `scatter` | Correlation or distribution; bubble and beeswarm variants |
| [High-Level](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-high-level.md) | `high-level` | End-to-end data stack on a container cluster |
| [Process](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-process.md) | `process` | Multi-actor sequential process with data handoffs |
| [Medallion](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-medallion.md) | `medallion` | Multi-tier data storage with quality levels and access policies |
| [Data flow](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-data-flow.md) | `data-flow` | Role-scoped data flow: who does what at each pipeline step |
| [DP integration](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-dp-integration.md) | `dp-integration` | Integration topology of a data platform — sources → core → consumers |
| [DP security matrix](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-dp-security-matrix.md) | `dp-security-matrix` | Per-role / per-component access permissions matrix |
| [Sankey](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-sankey.md) | `sankey` | A quantity splitting and merging across stages; band width = amount |
| [Fishbone](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-fishbone.md) | `fishbone` | Causes of one observed effect, grouped by category |
| [Wardley map](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-wardley.md) | `wardley` | Value chain against evolution — build, buy, what is moving |
| [Kanban](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-kanban.md) | `kanban` | Work-in-progress by state, with WIP limits and blocked items |
| [User journey](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-journey.md) | `journey` | What a person does across stages of an experience, and how it feels |
| [Deployment](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-deployment.md) | `deployment` | Where software runs — zones, hosts, artifacts, replicas, ports |
| [Dependency graph](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-dependency.md) | `dependency` | What depends on what, with fan-in and cycles |
| [UML class](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-uml-class.md) | `uml-class` | Classes with operations, inheritance, composition |
| [Story map](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-story-map.md) | `story-map` | Narrative backbone sliced into releases, with the cut line |
| [Database schema](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-db-schema.md) | `db-schema` | Physical tables: SQL types, constraints, indexes, column-level FKs |
