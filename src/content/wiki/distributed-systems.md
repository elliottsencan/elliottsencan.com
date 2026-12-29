---
title: Distributed systems
summary: >-
  Distributed systems theory governs how independent processes coordinate, fail,
  and recover — a foundation that underlies durable execution, container
  orchestration, multi-agent AI, networking, and formal verification alike.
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
compiled_at: '2026-12-29T01:37:04.340Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4561
    output_tokens: 1099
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
  cost_usd: 0.030168
---
The problems distributed systems solve keep recurring in new contexts. Processes must coordinate without shared memory, failures must be detected and recovered from, and state must remain consistent under concurrent writes. These constraints appear whether the system in question is a Kubernetes cluster, a CI pipeline, or a fleet of LLM agents.

Durable execution is one of the clearest applications. [Vanlightly's taxonomy](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) of stateless functions, sessions, and actors maps directly onto the state-and-behavior tradeoffs that distributed systems literature has long formalized. [Depot's CI orchestrator](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) demonstrates the practical stakes: a two-layer Lambda hierarchy with checkpointed state replaces a long-lived process, tolerating failure without losing progress.

At the infrastructure layer, [Radar](/reading/2026-05/2026-05-03t105238-radar-or-the-missing-open-source-kubernetes-ui) illustrates the operational complexity of multi-cluster Kubernetes deployments, where topology, events, and GitOps state must be unified across independent control planes. [Crawshaw's critique](/reading/2026-07/2026-07-05t170602-building-a-cloud) goes deeper, arguing that the wrong abstractions — fixed-resource VMs, slow remote block storage, expensive cross-node networking — are baked into how current clouds are built.

Networking fundamentals remain sharp. [Brooker's post](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) on TCP_NODELAY traces how Nagle's algorithm interacts with delayed ACKs to silently inflate latency in datacenter environments, an interaction most application developers never see until it becomes a crisis.

Observability across distributed services requires its own skill. [SigNoz's guide](/reading/2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code) covers span anatomy and critical-path analysis as tools for understanding systems you did not write, which is increasingly the normal condition in service-oriented architectures.

Perhaps the most striking reapplication of distributed systems theory is happening in AI research. Meiklejohn's series on multi-agent systems explicitly argues — in [the coordination installment](/reading/2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate) and [the open questions post](/reading/2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open) — that the MAS field is quietly rediscovering distributed systems without the vocabulary to name it. Problems like consensus (via the CALM theorem), shared mutable state (CRDTs for agent notebooks), backpressure, and failure recovery map directly onto decades of prior work. The [vocabulary post](/reading/2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the) adds that existing taxonomies expose gaps — unevolved agents, missing benchmarks — that the distributed systems literature could inform.

Formal verification of distributed protocols is an adjacent concern. [SysMoBench](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla) tests whether LLMs can generate TLA+ specs from real system code and finds that syntax comes easily but conformance does not: models recite textbook protocols rather than the actual implementations, which matters precisely because real systems deviate from their idealized descriptions in the ways that cause failures.

Performance gains in distributed pipelines also face a structural ceiling. [Breck's analysis](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter) shows how attention thresholds, discrete capacity increments, and pipeline backpressure mean that even order-of-magnitude speedups in one stage often do not change system-level outcomes — a reminder that distributed systems must be reasoned about as wholes, not as sums of their parts.
