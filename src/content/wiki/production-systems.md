---
title: Production systems
summary: >-
  The engineering decisions that govern how software runs in production, from
  durable workflow execution and container isolation to observability, testing
  strategy, and operational discipline when systems fail.
sources:
  - >-
    2026-04/2026-04-29t172018-how-to-build-scalable-web-apps-with-openais-privacy-filter
  - 2026-04/2026-04-30t231206-poolday
  - 2026-04/2026-04-30t231511-temporal
  - 2026-05/2026-05-01t112302-the-three-durable-function-forms
  - >-
    2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit
  - >-
    2026-05/2026-05-04t231858-how-container-filesystem-works-building-a-docker-like
  - 2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama
  - 2026-05/2026-05-05t135637-reddit-rdevops
  - >-
    2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning
  - 2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production
  - 2026-05/2026-05-18t113714-yaml-thats-norway-problem
  - 2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions
  - 2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching
  - >-
    2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure
  - >-
    2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - 2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering
  - >-
    2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code
  - 2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people
  - 2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown
  - >-
    2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week
  - 2026-06/2026-06-21t130559-what-is-inference-engineering
  - 2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter
  - >-
    2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters
  - 2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time
  - 2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix
compiled_at: '2026-12-29T01:43:28.761Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6701
    output_tokens: 1233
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
  cost_usd: 0.038598
---
Production systems sit at the intersection of correctness and operational reality. The gap between code that works in development and code that survives production is filled by a set of decisions that span execution models, failure handling, testing strategy, and observability.

Durable execution is one of the more consequential structural choices. [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so distributed applications can recover from failures without manual reconciliation. Jack Vanlightly's taxonomy [breaks this into three forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) — stateless functions, sessions, and actors — mapped along a behavior-state continuum, with Temporal, Restate, DBOS, and Resonate each occupying different positions. Depot CI takes a leaner variant of the same idea, using [AWS Lambda durable functions](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) to run a stateful, checkpointed CI orchestrator without keeping a long-lived process alive.

Container isolation shapes how production workloads are packaged and isolated. Building a Docker-like container from scratch using `unshare`, `mount`, and `pivot_root` [reveals how mount namespaces, mount propagation, and root filesystem isolation actually work](/reading/2026-05/2026-05-04t231858-how-container-filesystem-works-building-a-docker-like) beneath the abstractions most engineers rely on daily.

Operational discipline is as important as architecture. A set of [hard-won engineering rules](/reading/2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering) distilled from real incidents includes rolling back before debugging and treating every external dependency as a future outage. The GitHub merge queue incident, [analyzed by Trunk](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit), is a sharp example of how architectural choices made long before an incident determine whether a silent bug deletes thousands of lines from main or is avoided entirely.

Observability in production is not just about collecting data. [Distributed traces](/reading/2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code) require active interpretation, particularly in unfamiliar codebases, with critical-path analysis and span anatomy being practical entry points. For agentic systems, [LangChain's argument](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) is that traces alone accomplish little; feedback signals attached to traces are what turn observability into a learning loop.

Testing in production is a distinct problem from testing in staging. [Currents' decision framework](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production) draws the line between flows that belong in each environment and accounts for the operational costs of running Playwright tests against live systems. For security tooling, [Emphere's approach](/reading/2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people) uses fixture invariants and real-kernel runners with red runs that prove the system fails loudly rather than overclaiming certainty.

Performance optimization in production is bounded by factors that raw benchmarks ignore. Colin Breck identifies [three constraints](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter) — attention thresholds, discrete capacity increments, and pipeline backpressure — that explain why even order-of-magnitude gains often change nothing in practice. At the network layer, [Marc Brooker's case for TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) is that Nagle's algorithm is obsolete on modern datacenter hardware and silently kills latency through its interaction with delayed ACKs.

For LLM workloads specifically, production concerns converge on inference cost and reliability. Netflix [runs the full LLM serving stack in-house](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix), choosing vLLM over TensorRT-LLM and exposing an OpenAI-compatible API surface. KV cache persistence, [argued by Everpure](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching), reduces prefill costs by up to 20x by treating attention states as a reusable data asset rather than recomputing them per request.
