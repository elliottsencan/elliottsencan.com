---
title: Production systems
summary: >-
  The engineering decisions that govern how software runs reliably at scale,
  covering durability, observability, testing strategy, infrastructure
  constraints, and the operational habits that separate systems that survive
  incidents from those that cause them.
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
compiled_at: '2026-12-01T08:33:33.625Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6701
    output_tokens: 1189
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
  cost_usd: 0.037938
---
Production systems are where abstractions meet consequences. The gap between code that works in development and software that holds up under real load, real failures, and real users is bridged by a cluster of engineering disciplines that rarely appear on feature roadmaps but determine whether a product stays alive.

Durability is a recurring theme. [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so distributed applications can recover from failures automatically, and [Jack Vanlightly's taxonomy](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) of durable execution into stateless functions, sessions, and actors shows how platforms like Temporal, Restate, DBOS, and Resonate each make different tradeoffs along a behavior-state continuum. Depot applied these principles directly: their CI orchestrator uses [AWS Lambda durable functions](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) to run a stateful, checkpointed workflow scheduler without keeping a long-lived process alive.

Observability is not optional once a system is distributed. Reading spans in unfamiliar codebases requires understanding critical-path analysis and patterns like N+1 staircases, as [SigNoz's distributed tracing guide](/reading/2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code) explains. For agentic systems, [LangChain's Harrison Chase argues](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) that traces alone accomplish nothing without attached feedback signals; observability becomes useful only when it closes a learning loop.

Testing strategy requires deciding which checks belong in which environment. [Currents' decision framework](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production) for splitting Playwright tests between staging and production surfaces the real operational cost of running tests against live systems. Emphere went further for their container security tool: [their assurance platform](/reading/2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people) requires red runs that prove the system fails loudly when it overclaims, using real-kernel eBPF runners rather than mocks.

Infrastructure choices accumulate silently into performance or failure. [Marc Brooker's case for TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) argues that Nagle's algorithm is obsolete on datacenter hardware and that the Nagle/delayed-ACK interaction still silently kills latency. Container isolation works the same way: understanding how mount namespaces and pivot_root actually function, as [Ivan Velichko's from-scratch container walkthrough](/reading/2026-05/2026-05-04t231858-how-container-filesystem-works-building-a-docker-like) demonstrates, matters when debugging behavior that cannot be explained by the abstraction layer alone.

Performance gains do not automatically translate into production wins. [Colin Breck's analysis](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter) identifies three constraints, attention thresholds, discrete capacity increments, and pipeline backpressure, that explain why even order-of-magnitude improvements often change nothing measurable. The merge queue bug documented by [Trunk](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) illustrates a related problem: a GitHub architectural decision silently deleted thousands of lines from main branches, and the incident was avoided only by teams whose tooling made a different architectural choice about temp branches.

Operational discipline completes the picture. [Anton Zaides distills](/reading/2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering) lessons like rolling back before debugging and treating every external dependency as a future outage. Auditing a legacy Rails codebase, as [Ally Piechowski describes](/reading/2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week), starts with surfacing fear and knowledge gaps before touching any tooling. Production systems accumulate the decisions no one documented, and the work of understanding them is inseparable from keeping them running.
