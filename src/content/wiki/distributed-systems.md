---
title: Distributed systems
summary: >-
  Distributed systems thinking spans coordination protocols, durable execution,
  observability, and network primitives, with recurring evidence that the
  field's core formalisms remain underused even as new domains quietly
  rediscover them.
sources:
  - 2026-05/2026-05-01t112302-the-three-durable-function-forms
  - 2026-05/2026-05-03t105238-radar-or-the-missing-open-source-kubernetes-ui
  - >-
    2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the
  - >-
    2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate
  - >-
    2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open
  - >-
    2026-05/2026-05-04t231858-how-container-filesystem-works-building-a-docker-like
  - 2026-05/2026-05-05t135637-reddit-rdevops
  - 2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla
  - 2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions
  - 2026-05/2026-05-31t164554-jj-vcsjj
  - >-
    2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code
  - 2026-06/2026-06-21t231758-nasa-technical-report-20070005136
  - 2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter
  - 2026-07/2026-07-05t170602-building-a-cloud
  - 2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time
compiled_at: '2026-12-22T00:10:35.424Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4561
    output_tokens: 907
    cache_creation_input_tokens: 0
    cache_read_input_tokens: 0
  model: claude-sonnet-4-6
  pricing:
    model: claude-sonnet-4-6
    input_per_million: 3
    output_per_million: 15
    cache_read_per_million: 0.3
    cache_write_5m_per_million: 3.75
    priced_at: '2026-04-30'
  cost_usd: 0.027288
---
The problems distributed systems researchers solved decades ago keep resurfacing in new domains. Christopher Meiklejohn's multi-agent systems series makes this explicit: the [concluding post](/reading/2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open) notes that MAS research is quietly rediscovering distributed systems without the vocabulary to name it, pointing to unsolved problems like topology-to-reliability mapping, CRDTs for shared state, failure recovery, and backpressure protocols. An [earlier post in the series](/reading/2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate) makes the connection concrete by applying the CALM theorem to multi-agent coordination, arguing that the structure of coordination must match the structure of the task.

Formal specification is another area where distributed systems work is both underused and difficult to automate. A SIGOPS benchmark study [found](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla) that leading LLMs produce near-perfect TLA+ syntax but only around 46% conformance and 41% invariant scores when modeling real system code, because the models recite textbook protocols rather than faithfully capturing actual implementations.

On the operational side, durable execution frameworks represent a practical response to the state-and-failure problem. Jack Vanlightly's [taxonomy](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) organizes durable execution into three forms, stateless functions, sessions, and actors, mapped along a behavior-state continuum and implemented differently across Temporal, Restate, DBOS, and Resonate. Depot's CI orchestrator shows the pattern applied: [their implementation](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) uses AWS Lambda durable functions with a two-layer hierarchy and callback-driven coordination to run stateful CI workflows without a persistent process.

Observability in distributed systems requires reading evidence spread across many components. A SigNoz guide to [distributed tracing](/reading/2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code) covers span anatomy, critical-path analysis, and common patterns like N+1 staircases, with the practical goal of tracing a span back to responsible code in unfamiliar systems.

At the infrastructure layer, two pieces address foundational abstractions. David Crawshaw [argues](/reading/2026-07/2026-07-05t170602-building-a-cloud) that current cloud platforms rest on wrong primitives, VMs tied to fixed resources, slow remote block storage, and expensive networking, and that fixing distributed systems at scale requires rebuilding from those foundations. Marc Brooker makes a narrower but related point: [TCP_NODELAY should be the default](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) in datacenter environments, because Nagle's algorithm is obsolete and its interaction with delayed ACKs still silently degrades latency in systems that never turned it off.

Taken together, these sources suggest that distributed systems knowledge is both foundational and persistently underapplied, whether the gap appears in formal modeling, coordination theory, execution frameworks, or network configuration.
