# Diagram types

Inkline has 58 visual types. Ask for one in plain language and the skill routes to it, so you rarely need the type name. This page follows `skills/inkline/references/catalog.json`, the file the router reads. For thumbnails only, see the [Gallery](Gallery).

| Type | Id | Use it when |
|---|---|---|
| [Architecture](#architecture) | `architecture` | Components + connections in one system snapshot |
| [Architecture delta](#architecture-delta) | `architecture-delta` | Structural change between Before / After topologies, with a Changes ledger |
| [IT current-state](#it-current-state) | `it-state` | Legacy IT landscape by phase or department; the before picture |
| [Flowchart](#flowchart) | `flowchart` | Decision logic with branches |
| [Sequence](#sequence) | `sequence` | Time-ordered messages between actors |
| [State machine](#state-machine) | `state` | States + transitions + guards |
| [ER / data model](#er--data-model) | `er` | Entities + fields + relationships (conceptual/logical) |
| [Timeline](#timeline) | `timeline` | Events positioned in time |
| [Swimlane](#swimlane) | `swimlane` | Cross-functional process with handoffs |
| [Quadrant](#quadrant) | `quadrant` | Two-axis positioning / prioritization |
| [Radar / Spider](#radar--spider) | `radar` | Multiple entities scored across 3–5 quantitative criteria |
| [Polar chart](#polar-chart) | `polar` | One series across cyclic categories; angle = category, radius = magnitude |
| [Loop](#loop) | `loop` | Reinforcing cycle; the last step feeds the first |
| [Nested](#nested) | `nested` | Hierarchy through containment / scope |
| [Tree](#tree) | `tree` | Parent → children relationships |
| [Org chart](#org-chart) | `org-chart` | Human/agent/team ownership, reporting, routing, escalation |
| [Layer stack](#layer-stack) | `layers` | Stacked abstraction levels |
| [Exploded axonometric](#exploded-axonometric) | `exploded` | Parts of one object pulled apart along one axis: teardown, assembly order |
| [Axonometric plan](#axonometric-plan) | `axonometric-plan` | One floor or site seen from above at an angle |
| [Venn](#venn) | `venn` | Overlap between sets |
| [Pyramid / funnel](#pyramid--funnel) | `pyramid` | Ranked hierarchy or conversion drop-off |
| [Bar chart](#bar-chart) | `bar` | Quantitative comparison across categories |
| [Waterfall](#waterfall) | `waterfall` | A start total bridged to an end total by signed contributions |
| [Treemap](#treemap) | `treemap` | Part-of-whole where relative sizes are the story |
| [Heatmap](#heatmap) | `heatmap` | Cross-tabulated data; fill encodes value per cell |
| [Line chart](#line-chart) | `line` | Trends over time; slopegraph, ridgeline, streamgraph, bump variants |
| [Gantt](#gantt) | `gantt` | Tasks and phases on a timeline |
| [Scatter plot](#scatter-plot) | `scatter` | Correlation or distribution; bubble and beeswarm variants |
| [High-Level](#high-level) | `high-level` | End-to-end data stack on a container cluster |
| [Process](#process) | `process` | Multi-actor sequential process with data handoffs |
| [Medallion](#medallion) | `medallion` | Multi-tier data storage with quality levels and access policies |
| [Data flow](#data-flow) | `data-flow` | Role-scoped data flow: who does what at each pipeline step |
| [DP integration](#dp-integration) | `dp-integration` | Integration topology of a data platform — sources → core → consumers |
| [DP security matrix](#dp-security-matrix) | `dp-security-matrix` | Per-role / per-component access permissions matrix |
| [Sankey](#sankey) | `sankey` | A quantity splitting and merging across stages; band width = amount |
| [Fishbone](#fishbone) | `fishbone` | Causes of one observed effect, grouped by category |
| [Wardley map](#wardley-map) | `wardley` | Value chain against evolution — build, buy, what is moving |
| [Kanban](#kanban) | `kanban` | Work-in-progress by state, with WIP limits and blocked items |
| [User journey](#user-journey) | `journey` | What a person does across stages of an experience, and how it feels |
| [Service blueprint](#service-blueprint) | `service-blueprint` | What the customer sees vs what staff and systems do behind it, stage by stage, split by a line of visibility |
| [Section](#section) | `section` | One path cut open like a building section, to scale: a datum line, storeys above and below it sized by a measured value, parallel rooms sharing a floor |
| [Deployment](#deployment) | `deployment` | Where software runs — zones, hosts, artifacts, replicas, ports |
| [Dependency graph](#dependency-graph) | `dependency` | What depends on what, with fan-in and cycles |
| [UML class](#uml-class) | `uml-class` | Classes with operations, inheritance, composition |
| [Story map](#story-map) | `story-map` | Narrative backbone sliced into releases, with the cut line |
| [Database schema](#database-schema) | `db-schema` | Physical tables: SQL types, constraints, indexes, column-level FKs |
| [Trace waterfall](#trace-waterfall) | `trace` | One request or agent run as nested spans on a clock, with the critical path |
| [Event model](#event-model) | `event-model` | Screens, commands, events and views on one left-to-right strip |
| [Bowtie](#bowtie) | `bowtie` | One unwanted event with its threats, barriers and consequences |
| [Distribution](#distribution) | `distribution` | How one measured value is spread: histogram, percentiles, tail |
| [Causal loop](#causal-loop) | `causal-loop` | Variables with signed links that close into reinforcing and balancing loops |
| [Flame graph](#flame-graph) | `flame` | Nested cost added up: each box as wide as its share |
| [Schematic map](#schematic-map) | `schematic-map` | Regions, sites and routes, when place matters and distance does not |
| [Value stream map](#value-stream-map) | `value-stream` | Work time and waiting time for each step, with the lead time |
| [P&ID](#pid) | `pid` | Pipes, vessels, valves, instruments and control loops with tags |
| [Electrical single-line](#electrical-single-line) | `single-line` | Grid, transformer, busbar and feeders with breakers and ratings |
| [Fan chart](#fan-chart) | `fan-chart` | A forecast with widening uncertainty bands, or a futures cone |
| [Quantum circuit](#quantum-circuit) | `quantum-circuit` | Qubits as wires, gates in time order, measurement and corrections |

## Architecture

`architecture`: Components + connections in one system snapshot.

<img src="images/architecture.png" width="720" alt="Architecture example">

Ask with words like *architecture*, *system overview*, *components*, *services*, *microservices*, *integration map*.

Reference: [`type-architecture.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-architecture.md) · Example: [`example-architecture.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-architecture.html)

## Architecture delta

`architecture-delta`: Structural change between Before / After topologies, with a Changes ledger.

<img src="images/architecture-delta.png" width="720" alt="Architecture delta example">

Ask with words like *before and after*, *before/after*, *migration*, *re-architecture*, *service extraction*, *what changes*.

Reference: [`type-architecture-delta.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-architecture-delta.md) · Example: [`example-architecture-delta.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-architecture-delta.html)

## IT current-state

`it-state`: Legacy IT landscape by phase or department; the before picture.

<img src="images/it-state.png" width="720" alt="IT current-state example">

Ask with words like *current state*, *as-is*, *legacy landscape*, *it landscape*, *department systems*, *modernization*.

Reference: [`type-it-state.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-it-state.md) · Example: [`example-it-state.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-it-state.html)

## Flowchart

`flowchart`: Decision logic with branches.

<img src="images/flowchart.png" width="720" alt="Flowchart example">

Ask with words like *flowchart*, *flow chart*, *decision*, *if else*, *branching*, *algorithm*.

Reference: [`type-flowchart.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-flowchart.md) · Example: [`example-flowchart.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-flowchart.html)

### Counted flowchart

When the items were counted, one line is one real item and slim posts replace the boxes. You can count how many go each way.

<img src="images/flowchart-threads.png" width="720" alt="Counted flowchart example: 32 requests, 4 of which need a manager">

Ask with words like *draw one line for each request*. Value stream map and Bowtie are drawn the same way.

Reference: [`primitive-threads.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/primitive-threads.md) · Example: [`example-flowchart-threads.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-flowchart-threads.html)

## Sequence

`sequence`: Time-ordered messages between actors.

<img src="images/sequence.png" width="720" alt="Sequence example">

Ask with words like *sequence*, *sequence diagram*, *request response*, *message flow*, *api calls*, *handshake*.

Reference: [`type-sequence.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-sequence.md) · Example: [`example-sequence.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-sequence.html)

## State machine

`state`: States + transitions + guards.

<img src="images/state.png" width="720" alt="State machine example">

Ask with words like *state machine*, *states*, *transitions*, *status*, *statuses*, *fsm*.

Reference: [`type-state.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-state.md) · Example: [`example-state.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-state.html)

## ER / data model

`er`: Entities + fields + relationships (conceptual/logical).

<img src="images/er.png" width="720" alt="ER / data model example">

Ask with words like *er diagram*, *entity relationship*, *data model*, *domain model*, *entities*, *relationships*.

Reference: [`type-er.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-er.md) · Example: [`example-er.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-er.html)

## Timeline

`timeline`: Events positioned in time.

<img src="images/timeline.png" width="720" alt="Timeline example">

Ask with words like *timeline*, *history*, *milestones*, *release history*, *incident timeline*, *changelog*.

Reference: [`type-timeline.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-timeline.md) · Example: [`example-timeline.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-timeline.html)

## Swimlane

`swimlane`: Cross-functional process with handoffs.

<img src="images/swimlane.png" width="720" alt="Swimlane example">

Ask with words like *swimlane*, *swim lane*, *handoff*, *cross-functional*, *raci*, *who does what*.

Reference: [`type-swimlane.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-swimlane.md) · Example: [`example-swimlane.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-swimlane.html)

## Quadrant

`quadrant`: Two-axis positioning / prioritization.

<img src="images/quadrant.png" width="720" alt="Quadrant example">

Ask with words like *quadrant*, *2x2*, *matrix*, *impact effort*, *prioritization*, *positioning*.

Reference: [`type-quadrant.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-quadrant.md) · Example: [`example-quadrant.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-quadrant.html)

## Radar / Spider

`radar`: Multiple entities scored across 3–5 quantitative criteria.

<img src="images/radar.png" width="720" alt="Radar / Spider example">

Ask with words like *radar*, *spider*, *spider chart*, *scorecard*, *compare vendors*, *skill profile*.

Reference: [`type-radar.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-radar.md) · Example: [`example-radar.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-radar.html)

## Polar chart

`polar`: One series across cyclic categories; angle = category, radius = magnitude.

<img src="images/polar.png" width="720" alt="Polar chart example">

Ask with words like *polar*, *radial*, *rose chart*, *by hour of day*, *by month cyclic*, *radial lollipop*.

Reference: [`type-polar.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-polar.md) · Example: [`example-polar.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-polar.html)

## Loop

`loop`: Reinforcing cycle; the last step feeds the first.

<img src="images/loop.png" width="720" alt="Loop example">

Ask with words like *loop*, *flywheel*, *feedback loop*, *cycle*, *virtuous cycle*, *operating loop*.

Reference: [`type-loop.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-loop.md) · Example: [`example-loop.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-loop.html)

## Nested

`nested`: Hierarchy through containment / scope.

<img src="images/nested.png" width="720" alt="Nested example">

Ask with words like *nested*, *containment*, *scope*, *inside of*, *trust zones*, *boundaries*.

Reference: [`type-nested.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-nested.md) · Example: [`example-nested.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-nested.html)

## Tree

`tree`: Parent → children relationships.

<img src="images/tree.png" width="720" alt="Tree example">

Ask with words like *tree*, *hierarchy*, *taxonomy*, *file tree*, *breakdown*, *decomposition*.

Reference: [`type-tree.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-tree.md) · Example: [`example-tree.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-tree.html)

## Org chart

`org-chart`: Human/agent/team ownership, reporting, routing, escalation.

<img src="images/org-chart.png" width="720" alt="Org chart example">

Ask with words like *org chart*, *organization*, *reporting line*, *team structure*, *who reports*, *escalation*.

Reference: [`type-org-chart.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-org-chart.md) · Example: [`example-org-chart.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-org-chart.html)

## Layer stack

`layers`: Stacked abstraction levels.

<img src="images/layers.png" width="720" alt="Layer stack example">

Ask with words like *layers*, *layer stack*, *stack*, *osi*, *tech stack*, *abstraction levels*.

Reference: [`type-layers.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-layers.md) · Example: [`example-layers.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-layers.html)

## Exploded axonometric

`exploded`: Parts of one object pulled apart along one axis: teardown, assembly order.

<img src="images/exploded.png" width="720" alt="Exploded axonometric example">

Ask with words like *exploded*, *exploded view*, *teardown*, *assembly*, *parts of*, *unboxing*.

Reference: [`type-exploded.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-exploded.md) · Example: [`example-exploded.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-exploded.html)

## Axonometric plan

`axonometric-plan`: One floor or site seen from above at an angle.

<img src="images/axonometric-plan.png" width="720" alt="Axonometric plan example">

Ask with words like *floor plan*, *site plan*, *isometric floor*, *layout of the plant*, *shop floor layout*, *campus*.

Reference: [`type-axonometric-plan.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-axonometric-plan.md) · Example: [`example-axonometric-plan.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-axonometric-plan.html)

## Venn

`venn`: Overlap between sets.

<img src="images/venn.png" width="720" alt="Venn example">

Ask with words like *venn*, *overlap*, *intersection*, *sweet spot*, *common between*, *shared by*.

Reference: [`type-venn.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-venn.md) · Example: [`example-venn.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-venn.html)

## Pyramid / funnel

`pyramid`: Ranked hierarchy or conversion drop-off.

<img src="images/pyramid.png" width="720" alt="Pyramid / funnel example">

Ask with words like *pyramid*, *funnel*, *conversion*, *drop-off*, *hierarchy of needs*, *maslow*.

Reference: [`type-pyramid.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-pyramid.md) · Example: [`example-pyramid.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-pyramid.html)

## Bar chart

`bar`: Quantitative comparison across categories.

<img src="images/bar.png" width="720" alt="Bar chart example">

Ask with words like *bar chart*, *bar*, *column chart*, *compare counts*, *by category*, *dumbbell*.

Reference: [`type-bar.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-bar.md) · Example: [`example-bar.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-bar.html)

## Waterfall

`waterfall`: A start total bridged to an end total by signed contributions.

<img src="images/waterfall.png" width="720" alt="Waterfall example">

Ask with words like *waterfall*, *bridge chart*, *budget bridge*, *variance bridge*, *from x to y total*, *headcount delta*.

Reference: [`type-waterfall.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-waterfall.md) · Example: [`example-waterfall.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-waterfall.html)

## Treemap

`treemap`: Part-of-whole where relative sizes are the story.

<img src="images/treemap.png" width="720" alt="Treemap example">

Ask with words like *treemap*, *part of whole*, *share of*, *disk usage*, *bundle size*, *marimekko*.

Reference: [`type-treemap.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-treemap.md) · Example: [`example-treemap.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-treemap.html)

## Heatmap

`heatmap`: Cross-tabulated data; fill encodes value per cell.

<img src="images/heatmap.png" width="720" alt="Heatmap example">

Ask with words like *heatmap*, *heat map*, *matrix of values*, *cross tab*, *calendar heatmap*, *by day and hour*.

Reference: [`type-heatmap.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-heatmap.md) · Example: [`example-heatmap.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-heatmap.html)

## Line chart

`line`: Trends over time; slopegraph, ridgeline, streamgraph, bump variants.

<img src="images/line.png" width="720" alt="Line chart example">

Ask with words like *line chart*, *trend*, *time series*, *slopegraph*, *ridgeline*, *streamgraph*.

Reference: [`type-line.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-line.md) · Example: [`example-line.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-line.html)

## Gantt

`gantt`: Tasks and phases on a timeline.

<img src="images/gantt.png" width="720" alt="Gantt example">

Ask with words like *gantt*, *roadmap*, *project plan*, *schedule*, *phases and tasks*, *q1 q2*.

Reference: [`type-gantt.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-gantt.md) · Example: [`example-gantt.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-gantt.html)

## Scatter plot

`scatter`: Correlation or distribution; bubble and beeswarm variants.

<img src="images/scatter.png" width="720" alt="Scatter plot example">

Ask with words like *scatter*, *correlation*, *distribution*, *bubble chart*, *beeswarm*, *x vs y*.

Reference: [`type-scatter.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-scatter.md) · Example: [`example-scatter.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-scatter.html)

## High-Level

`high-level`: End-to-end data stack on a container cluster.

<img src="images/high-level.png" width="720" alt="High-Level example">

Ask with words like *data stack*, *data platform overview*, *ingestion storage query*, *kubernetes data stack*, *lakehouse overview*, *analytics stack*.

Reference: [`type-high-level.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-high-level.md) · Example: [`example-high-level.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-high-level.html)

## Process

`process`: Multi-actor sequential process with data handoffs.

<img src="images/process.png" width="720" alt="Process example">

Ask with words like *process*, *business process*, *workflow*, *procedure*, *steps*, *approval process*.

Reference: [`type-process.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-process.md) · Example: [`example-process.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-process.html)

## Medallion

`medallion`: Multi-tier data storage with quality levels and access policies.

<img src="images/medallion.png" width="720" alt="Medallion example">

Ask with words like *medallion*, *bronze silver gold*, *data tiers*, *raw curated*, *lakehouse layers*, *data quality tiers*.

Reference: [`type-medallion.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-medallion.md) · Example: [`example-medallion.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-medallion.html)

## Data flow

`data-flow`: Role-scoped data flow: who does what at each pipeline step.

<img src="images/data-flow.png" width="720" alt="Data flow example">

Ask with words like *data flow*, *pipeline*, *etl*, *elt*, *ingestion*, *transform*.

Reference: [`type-data-flow.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-data-flow.md) · Example: [`example-data-flow.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-data-flow.html)

## DP integration

`dp-integration`: Integration topology of a data platform — sources → core → consumers.

<img src="images/dp-integration.png" width="720" alt="DP integration example">

Ask with words like *data platform integration*, *source systems*, *consumers*, *integration topology*, *sources and sinks*, *connectors*.

Reference: [`type-dp-integration.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-dp-integration.md) · Example: [`example-dp-integration.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-dp-integration.html)

## DP security matrix

`dp-security-matrix`: Per-role / per-component access permissions matrix.

<img src="images/dp-security-matrix.png" width="720" alt="DP security matrix example">

Ask with words like *permissions*, *access matrix*, *rbac*, *who can access*, *role permissions*, *security matrix*.

Reference: [`type-dp-security-matrix.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-dp-security-matrix.md) · Example: [`example-dp-security-matrix.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-dp-security-matrix.html)

## Sankey

`sankey`: A quantity splitting and merging across stages; band width = amount.

<img src="images/sankey.png" width="720" alt="Sankey example">

Ask with words like *sankey*, *flow of money*, *energy flow*, *where does it go*, *split and merge*, *budget allocation flow*.

Reference: [`type-sankey.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-sankey.md) · Example: [`example-sankey.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-sankey.html)

## Fishbone

`fishbone`: Causes of one observed effect, grouped by category.

<img src="images/fishbone.png" width="720" alt="Fishbone example">

Ask with words like *fishbone*, *ishikawa*, *root cause*, *rca*, *causes of*, *why did it fail*.

Reference: [`type-fishbone.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-fishbone.md) · Example: [`example-fishbone.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-fishbone.html)

## Wardley map

`wardley`: Value chain against evolution — build, buy, what is moving.

<img src="images/wardley.png" width="720" alt="Wardley map example">

Ask with words like *wardley*, *value chain*, *evolution*, *build vs buy*, *commodity*, *strategy map*.

Reference: [`type-wardley.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-wardley.md) · Example: [`example-wardley.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-wardley.html)

## Kanban

`kanban`: Work-in-progress by state, with WIP limits and blocked items.

<img src="images/kanban.png" width="720" alt="Kanban example">

Ask with words like *kanban*, *board*, *wip*, *work in progress*, *todo doing done*, *blocked items*.

Reference: [`type-kanban.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-kanban.md) · Example: [`example-kanban.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-kanban.html)

## User journey

`journey`: What a person does across stages of an experience, and how it feels.

<img src="images/journey.png" width="720" alt="User journey example">

Ask with words like *user journey*, *customer journey*, *journey map*, *experience map*, *pain points*, *touchpoints*.

Reference: [`type-journey.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-journey.md) · Example: [`example-journey.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-journey.html)

## Service blueprint

`service-blueprint`: What the customer sees vs what staff and systems do behind it, stage by stage, split by a line of visibility.

<img src="images/service-blueprint.png" width="720" alt="Service blueprint example">

Ask with words like *service blueprint*, *frontstage*, *backstage*, *line of visibility*, *onstage*, *offstage*.

Reference: [`type-service-blueprint.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-service-blueprint.md) · Example: [`example-service-blueprint.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-service-blueprint.html)

## Section

`section`: One path cut open like a building section, to scale: a datum line, storeys above and below it sized by a measured value, parallel rooms sharing a floor.

<img src="images/section.png" width="720" alt="Section example">

Ask with words like *section*, *architectural section*, *cross section*, *cross-section*, *cut in section*, *latency budget*.

Reference: [`type-section.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-section.md) · Example: [`example-section.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-section.html)

## Deployment

`deployment`: Where software runs — zones, hosts, artifacts, replicas, ports.

<img src="images/deployment.png" width="720" alt="Deployment example">

Ask with words like *deployment*, *where it runs*, *hosts*, *servers*, *pods*, *kubernetes*.

Reference: [`type-deployment.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-deployment.md) · Example: [`example-deployment.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-deployment.html)

## Dependency graph

`dependency`: What depends on what, with fan-in and cycles.

<img src="images/dependency.png" width="720" alt="Dependency graph example">

Ask with words like *dependency*, *dependencies*, *dependency graph*, *depends on*, *imports*, *package graph*.

Reference: [`type-dependency.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-dependency.md) · Example: [`example-dependency.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-dependency.html)

## UML class

`uml-class`: Classes with operations, inheritance, composition.

<img src="images/uml-class.png" width="720" alt="UML class example">

Ask with words like *uml*, *class diagram*, *classes*, *inheritance*, *interfaces*, *composition*.

Reference: [`type-uml-class.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-uml-class.md) · Example: [`example-uml-class.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-uml-class.html)

## Story map

`story-map`: Narrative backbone sliced into releases, with the cut line.

<img src="images/story-map.png" width="720" alt="Story map example">

Ask with words like *story map*, *user story map*, *mvp slice*, *release slices*, *backbone*, *walking skeleton*.

Reference: [`type-story-map.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-story-map.md) · Example: [`example-story-map.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-story-map.html)

## Database schema

`db-schema`: Physical tables: SQL types, constraints, indexes, column-level FKs.

<img src="images/db-schema.png" width="720" alt="Database schema example">

Ask with words like *database schema*, *db schema*, *tables*, *sql schema*, *columns*, *foreign keys*.

Reference: [`type-db-schema.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-db-schema.md) · Example: [`example-db-schema.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-db-schema.html)

## Trace waterfall

`trace`: One request or agent run as nested spans on a clock, with the critical path.

<img src="images/trace.png" width="720" alt="Trace waterfall example">

Ask with words like *trace*, *distributed trace*, *trace waterfall*, *spans*, *slow request*, *critical path of a request*.

Reference: [`type-trace.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-trace.md) · Example: [`example-trace.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-trace.html)

## Event model

`event-model`: Screens, commands, events and views on one left-to-right strip.

<img src="images/event-model.png" width="720" alt="Event model example">

Ask with words like *event model*, *event modeling*, *event modelling*, *event storming*, *event sourcing*, *event sourced*.

Reference: [`type-event-model.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-event-model.md) · Example: [`example-event-model.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-event-model.html)

## Bowtie

`bowtie`: One unwanted event with its threats, barriers and consequences.

<img src="images/bowtie.png" width="720" alt="Bowtie example">

Ask with words like *bowtie*, *bow tie*, *bow-tie*, *top event*, *threats and consequences*, *preventive barriers*.

Reference: [`type-bowtie.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-bowtie.md) · Example: [`example-bowtie.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-bowtie.html)

## Distribution

`distribution`: How one measured value is spread: histogram, percentiles, tail.

<img src="images/distribution.png" width="720" alt="Distribution example">

Ask with words like *distribution of*, *histogram*, *percentiles*, *p95*, *p99*, *long tail*.

Reference: [`type-distribution.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-distribution.md) · Example: [`example-distribution.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-distribution.html)

## Causal loop

`causal-loop`: Variables with signed links that close into reinforcing and balancing loops.

<img src="images/causal-loop.png" width="720" alt="Causal loop example">

Ask with words like *causal loop*, *causal loop diagram*, *feedback loops*, *reinforcing loop*, *balancing loop*, *stock and flow*.

Reference: [`type-causal-loop.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-causal-loop.md) · Example: [`example-causal-loop.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-causal-loop.html)

## Flame graph

`flame`: Nested cost added up: each box as wide as its share.

<img src="images/flame.png" width="720" alt="Flame graph example">

Ask with words like *flame graph*, *flamegraph*, *icicle*, *profiler*, *cpu profile*, *performance profile*.

Reference: [`type-flame.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-flame.md) · Example: [`example-flame.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-flame.html)

## Schematic map

`schematic-map`: Regions, sites and routes, when place matters and distance does not.

<img src="images/schematic-map.png" width="720" alt="Schematic map example">

Ask with words like *schematic map*, *metro map*, *tube map*, *subway map*, *data residency*, *cloud regions*.

Reference: [`type-schematic-map.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-schematic-map.md) · Example: [`example-schematic-map.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-schematic-map.html)

## Value stream map

`value-stream`: Work time and waiting time for each step, with the lead time.

<img src="images/value-stream.png" width="720" alt="Value stream map example">

Ask with words like *value stream*, *value stream map*, *value stream mapping*, *vsm*, *lead time*, *waiting time*.

Reference: [`type-value-stream.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-value-stream.md) · Example: [`example-value-stream.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-value-stream.html)

## P&ID

`pid`: Pipes, vessels, valves, instruments and control loops with tags.

<img src="images/pid.png" width="720" alt="P&amp;ID example">

Ask with words like *p&id*, *pid*, *piping and instrumentation*, *piping*, *process plant*, *control loop*.

Reference: [`type-pid.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-pid.md) · Example: [`example-pid.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-pid.html)

## Electrical single-line

`single-line`: Grid, transformer, busbar and feeders with breakers and ratings.

<img src="images/single-line.png" width="720" alt="Electrical single-line example">

Ask with words like *single-line diagram*, *single line diagram*, *one-line diagram*, *electrical single-line*, *electrical diagram*, *electrical supply*.

Reference: [`type-single-line.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-single-line.md) · Example: [`example-single-line.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-single-line.html)

## Fan chart

`fan-chart`: A forecast with widening uncertainty bands, or a futures cone.

<img src="images/fan-chart.png" width="720" alt="Fan chart example">

Ask with words like *fan chart*, *forecast chart*, *forecast with a range*, *forecast range*, *forecast with uncertainty*, *uncertainty bands*.

Reference: [`type-fan-chart.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-fan-chart.md) · Example: [`example-fan-chart.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-fan-chart.html)

## Quantum circuit

`quantum-circuit`: Qubits as wires, gates in time order, measurement and corrections.

<img src="images/quantum-circuit.png" width="720" alt="Quantum circuit example">

Ask with words like *quantum circuit*, *qubit*, *qubits*, *quantum gates*, *hadamard*, *cnot*.

Reference: [`type-quantum-circuit.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/type-quantum-circuit.md) · Example: [`example-quantum-circuit.html`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/assets/example-quantum-circuit.html)
