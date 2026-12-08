---
title: Distributed systems
summary: >-
  Distributed systems thinking spans coordination protocols, durable execution
  patterns, observability tooling, and infrastructure abstractions — a set of
  unsolved problems that keeps resurfacing across cloud platforms, multi-agent
  AI, and CI pipelines.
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
compiled_at: '2026-12-08T06:06:08.188Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4561
    output_tokens: 984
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
  cost_usd: 0.028443
---
Distributed systems is not a single technology but a cluster of recurring problems: how do you coordinate state across processes that can fail independently, how do you reason about ordering and consistency, and how do you observe what actually happened after the fact?

The coordination problem appears in multiple guises. Christopher Meiklejohn's series on multi-agent systems argues explicitly that the field is [rediscovering distributed systems without the vocabulary to name it](/reading/2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open). Part 5 of that series [maps the CALM theorem and CRDTs directly onto multi-agent coordination problems](/reading/2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate), noting that coordination structure must match task structure — a claim borrowed straight from distributed systems theory.

Durable execution is a narrower answer to the state-and-failure problem. Jack Vanlightly's taxonomy of [stateless functions, sessions, and actors](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps how Temporal, Restate, DBOS, and Resonate each trade off behavior and state. Depot's CI orchestrator applies one of those patterns in practice, using [AWS Lambda durable functions to run a checkpointed workflow scheduler](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) without a long-lived process.

Observability is the other side of coordination: after something goes wrong, how do you reconstruct what happened? A practical guide to [reading distributed traces in unfamiliar codebases](/reading/2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code) covers span anatomy and critical-path analysis — the diagnostic vocabulary that makes distributed execution legible. Formal verification is a complementary approach; SysMoBench's benchmark of LLMs on [TLA+ spec generation from real system code](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla) finds that models score near-perfectly on syntax but only around 46% on conformance, because they recite textbook protocols rather than modeling actual implementations.

At the infrastructure layer, David Crawshaw argues that [today's cloud platforms are built on wrong abstractions](/reading/2026-07/2026-07-05t170602-building-a-cloud) — VMs tied to fixed resources, slow remote block storage, expensive networking — problems that are, at root, distributed systems design choices baked in decades ago. Marc Brooker makes a narrower but related point: [Nagle's algorithm is obsolete in modern datacenters](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) and its interaction with delayed ACKs still silently kills latency because the defaults were set for a different era. Colin Breck adds that even after fixing latency, [pipeline backpressure and discrete capacity increments mean performance gains often fail to change outcomes](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter) — a systems-level constraint that sits above any single node's throughput.

Kubernetes sits in the middle of this landscape as the dominant runtime for distributed workloads. Radar positions itself as [a unified UI across multiple clusters](/reading/2026-05/2026-05-03t105238-radar-or-the-missing-open-source-kubernetes-ui), replacing the patchwork of kubectl and other tools that platform teams currently use to observe cluster topology and GitOps state.
