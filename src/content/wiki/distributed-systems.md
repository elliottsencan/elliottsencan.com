---
title: Distributed systems
summary: >-
  The theory and practice of coordinating computation across multiple processes
  or machines, covering durability, observability, formal verification,
  networking, and the abstractions that hold it all together.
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
compiled_at: '2026-12-01T08:27:17.222Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4561
    output_tokens: 1103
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
  cost_usd: 0.030228
---
Distributed systems problems keep resurfacing even when practitioners do not name them as such. Christopher Meiklejohn's multi-agent systems series makes this explicit: the concluding post [argues directly](https://christophermeiklejohn.com/ai/agents/mas-series/2026/05/01/mas-series-08-open-questions.html) that the MAS field is rediscovering distributed systems concepts — topology-to-reliability mapping, CRDTs for shared state, failure recovery, backpressure — without the vocabulary to identify them [Getting Up to Speed on Multi-Agent Systems, Part 8](/reading/2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open). An earlier post in the same series invokes the CALM theorem and argues that coordination structure must match task structure [Getting Up to Speed on Multi-Agent Systems, Part 5](/reading/2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate).

Formal verification is one place classical distributed systems thinking is rigorously tested. A SIGOPS study benchmarked leading LLMs on generating TLA+ specifications from real system code and found near-perfect syntax scores but only roughly 46% conformance and 41% invariant scores, concluding that models recite textbook protocols rather than capturing actual implementations [Can LLMs model real-world systems in TLA+?](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla).

Durability is a recurring practical concern. Jack Vanlightly's taxonomy of durable execution maps three forms — stateless functions, sessions, and actors — along a behavior-state continuum, showing how platforms like Temporal, Restate, DBOS, and Resonate each implement these patterns [The Three Durable Function Forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms). Depot's CI orchestrator applies one of these patterns in production, using AWS Lambda durable functions to run a stateful, checkpointed workflow scheduler without keeping a long-lived process alive [Building CI with Lambda durable functions](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions).

Observability in distributed systems requires reading traces that span many services. A SigNoz guide covers span anatomy, critical-path analysis, and common patterns like N+1 staircases as tools for diagnosing unfamiliar codebases [How to read distributed traces when you didn't write the code](/reading/2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code).

At the networking layer, Marc Brooker makes the case that Nagle's algorithm is obsolete on modern datacenter hardware and that the Nagle/delayed-ACK interaction silently kills latency, recommending TCP_NODELAY as the default [It's always TCP_NODELAY. Every damn time.](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time). One level up, Colin Breck identifies three constraints — attention thresholds, discrete capacity increments, and pipeline backpressure — that explain why even order-of-magnitude performance improvements often fail to change outcomes in systems as a whole [When Impressive Performance Gains Do Not Matter](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter).

Infrastructure abstractions sit underneath all of this. David Crawshaw argues that today's cloud platforms rest on wrong foundations — VMs tied to fixed resources, slow remote block storage, expensive networking — and that the right abstractions have yet to be standardized [Building a Cloud](/reading/2026-07/2026-07-05t170602-building-a-cloud). Kubernetes, one of the dominant runtime environments for distributed workloads, still lacks coherent tooling for operators: Radar presents itself as a unified UI replacing the patchwork of kubectl and assorted dashboards [Radar](/reading/2026-05/2026-05-03t105238-radar-or-the-missing-open-source-kubernetes-ui).
