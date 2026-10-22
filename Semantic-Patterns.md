# Semantic patterns

A semantic pattern describes the behavior you want to show, such as a bottleneck, a threat model or a RACI matrix. Each pattern is drawn with an existing visual type; patterns never add types (see [ADR 0002](Architecture-Decisions)). There are 19 patterns. Their primitives, budgets and anti-patterns are in [`semantic-patterns.md`](https://github.com/sriinnu/inkline/blob/main/skills/inkline/references/semantic-patterns.md).

| Pattern | Drawn as | Example keywords |
|---|---|---|
| Fan-in queue / bottleneck | [Data flow](Diagram-Types#data-flow) | bottleneck, queue depth, fan-in, backpressure, finite capacity, throughput limit |
| Stage framework with semantic slots | [Process](Diagram-Types#process) | stage gate, question input governance output, semantic slots, phase gate framework |
| Unstructured input → structured artifact | [Data flow](Diagram-Types#data-flow) | unstructured to structured, conversation becomes, notes into a spec, transcript to ticket, messy input |
| Paired policy-evaluation traces | [Flowchart](Diagram-Types#flowchart) | policy evaluation, rule trace, pass fail skipped, first divergence, two traces, why was it denied |
| Secure paved road | [Architecture](Diagram-Types#architecture) | paved road, trust boundary, permitted path, forbidden path, ingress path, deploy path |
| Governance / control catalog | [Layer stack](Diagram-Types#layer-stack) | control catalog, where controls are enforced, governance controls, compliance controls |
| Compensating security layers | [Layer stack](Diagram-Types#layer-stack) | defense in depth, compensating control, residual risk, security layers |
| Traceable block decomposition | [Tree](Diagram-Types#tree) | block decomposition, requirement ids, per-block io, traceable decomposition, system breakdown with ids |
| Lifecycle phase map | [State machine](Diagram-Types#state-machine) | lifecycle, phases with retries, cancellation, terminal outcome, job lifecycle, order lifecycle |
| ML training / serving pipeline | [Data flow](Diagram-Types#data-flow) | ml pipeline, training pipeline, model training, model serving, feature store, model registry |
| RAG pipeline | [Data flow](Diagram-Types#data-flow) | rag, retrieval augmented, retrieval-augmented, vector store, vector database, embeddings |
| Agent loop | [Loop](Diagram-Types#loop) | agent loop, ai agent, llm agent, tool calls, tool calling, plan act observe |
| Incident timeline / postmortem | [Timeline](Diagram-Types#timeline) | incident timeline, postmortem, post-mortem, outage, incident review, time to detect |
| Runbook decision flow | [Flowchart](Diagram-Types#flowchart) | runbook, playbook, alert fires, remediation, incident response, triage steps |
| Threat model (data flow with trust boundaries) | [Data flow](Diagram-Types#data-flow) | threat model, threat modeling, threat modelling, stride, trust boundary, trust boundaries |
| Now / next / later roadmap | [Kanban](Diagram-Types#kanban) | now next later, now / next / later, now, next, later, roadmap by horizon, roadmap without dates, outcome roadmap |
| OKR / KPI tree | [Tree](Diagram-Types#tree) | okr, okrs, key results, kpi tree, metric tree, driver tree |
| RACI matrix | [DP security matrix](Diagram-Types#dp-security-matrix) | raci, rapid, daci, responsible accountable, who is accountable, responsibility matrix |
| Study flow (PRISMA / CONSORT) | [Flowchart](Diagram-Types#flowchart) | prisma, consort, systematic review, participant flow, screening and exclusions, cohort selection |

## Domain variants

| Variant | Drawn as | Reference |
|---|---|---|
| UNS / MQTT topic tree | [Tree](Diagram-Types#tree) | `pack-industrial.md` |
| Purdue / ISA-95 levels | [Layer stack](Diagram-Types#layer-stack) | `pack-industrial.md` |
| ISA-18.2 alarm lifecycle | [State machine](Diagram-Types#state-machine) | `pack-industrial.md` |

## Who these help

- **Architects and backend engineers:** secure paved road, threat model, fan-in bottleneck, lifecycle phase map, ML and RAG pipelines.
- **Leaders and product:** now / next / later roadmap, OKR / KPI tree, RACI matrix, stage framework.
- **Researchers:** study flow (PRISMA / CONSORT) for systematic reviews and trials.
- **Operations:** incident timeline, runbook decision flow, compensating security layers.
