# Semantic patterns

A semantic pattern describes the behavior you want to show, such as a bottleneck or a feedback loop. Each pattern maps to a visual type. Patterns never add new visual types (see [ADR 0002](Architecture-Decisions)).

| Pattern | Maps to type | Example keywords |
|---|---|---|
| Fan-in queue / bottleneck | `data-flow` | bottleneck, queue depth, fan-in, backpressure, finite capacity, throughput limit |
| Stage framework with semantic slots | `process` | stage gate, question input governance output, semantic slots, phase gate framework |
| Unstructured input → structured artifact | `data-flow` | unstructured to structured, conversation becomes, notes into a spec, transcript to ticket, messy input |
| Paired policy-evaluation traces | `flowchart` | policy evaluation, rule trace, pass fail skipped, first divergence, two traces, why was it denied |
| Secure paved road | `architecture` | paved road, trust boundary, permitted path, forbidden path, ingress path, deploy path |
| Governance / control catalog | `layers` | control catalog, where controls are enforced, governance controls, compliance controls |
| Compensating security layers | `layers` | defense in depth, compensating control, residual risk, security layers |
| Traceable block decomposition | `tree` | block decomposition, requirement ids, per-block io, traceable decomposition, system breakdown with ids |
| Lifecycle phase map | `state` | lifecycle, phases with retries, cancellation, terminal outcome, job lifecycle, order lifecycle |
