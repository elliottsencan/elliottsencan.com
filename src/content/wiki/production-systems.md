---
title: Production systems
summary: >-
  The engineering concerns that surface when software runs at scale in real
  environments: failure recovery, observability, performance constraints,
  testing strategy, and the operational discipline required to keep complex
  systems reliable.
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
compiled_at: '2026-12-22T00:17:06.953Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6701
    output_tokens: 1089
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
  cost_usd: 0.036438
---
Production systems expose a category of concerns that are mostly invisible during development: what happens when a process crashes mid-workflow, when a dependency degrades silently, when a performance gain that looks impressive in benchmarks changes nothing in practice.

Failure recovery is one of the core concerns. [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so distributed applications can resume automatically without manual reconciliation. [The Three Durable Function Forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps this space further, proposing a taxonomy of stateless functions, sessions, and actors along a behavior-state continuum, and showing how Temporal, Restate, DBOS, and Resonate each implement these patterns differently. [Depot's CI orchestrator](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) applies the same principle using AWS Lambda durable functions, running a stateful checkpointed scheduler without keeping a long-lived process alive.

Observability is a related constraint. Distributed traces give engineers a window into what actually happened in production, but [reading those traces in unfamiliar codebases](/reading/2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code) requires understanding span anatomy, critical-path analysis, and common patterns like N+1 staircases. For agentic systems, [LangChain's argument](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) is that traces alone are insufficient: attaching feedback signals to traces is what turns observability into a learning loop.

Testing strategy shifts when the target is production rather than staging. [Playwright testing guidance](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production) distinguishes which flows belong in each environment and names the operational costs of running tests against live systems. [Emphere's approach to a container security tool](/reading/2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people) goes further, using fixture invariants and real-kernel eBPF runners, with red runs specifically designed to prove the system fails loudly rather than overclaiming certainty.

Performance work in production is governed by constraints that benchmarks rarely capture. [Colin Breck's analysis](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter) identifies three: attention thresholds, discrete capacity increments, and pipeline backpressure. Even order-of-magnitude gains often fail to change outcomes because the bottleneck sits elsewhere. At the network layer, [Marc Brooker's case for TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) is a pointed example: Nagle's algorithm silently kills latency in datacenter environments because application-layer protocols have already solved the tiny-packet problem it was designed to address.

Operational discipline around data integrity matters too. [Enforcing DB layer ownership via AST-based linters](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters) prevents manual commits from leaking across abstraction boundaries, a category of error that tends to surface only under production load. [The merge queue incident analyzed by Trunk](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) illustrates a related failure mode: a GitHub bug silently deleted thousands of lines from main branches because temp branches were built off the wrong base commit.

[The Unwritten Laws of Software Engineering](/reading/2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering) distills several of these themes into operational rules: roll back before debugging, treat every external dependency as a future outage. That framing captures what production systems demand that pre-production does not: a default assumption that things will break, and architecture designed around that assumption rather than against it.
