---
title: Production systems
summary: >-
  The architecture, reliability patterns, and operational discipline required to
  run software in production, spanning durable execution, observability, testing
  strategy, infrastructure constraints, and the hidden complexity that surfaces
  only under real load.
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
compiled_at: '2026-12-08T06:12:09.478Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6701
    output_tokens: 1188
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
  cost_usd: 0.037923
---
Production systems expose assumptions that staging never will. The gap between a working prototype and a system that runs reliably under real traffic, recovers from failures, and remains operable over time is where most engineering complexity actually lives.

Durable execution is one of the clearest examples of this gap. [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so distributed applications recover from failures without manual reconciliation. [Jack Vanlightly's taxonomy](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps this space into three forms — stateless functions, sessions, and actors — and shows how platforms like Temporal, Restate, DBOS, and Resonate implement them differently. [Depot's CI orchestrator](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) applies the same pattern at the infrastructure layer, using AWS Lambda durable functions in a two-layer hierarchy to run a stateful scheduler without keeping a long-lived process alive.

Reliability in production is often less about uptime and more about how systems fail. The [GitHub merge queue incident](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) illustrates how a subtle base-commit bug silently deleted thousands of lines from main branches before anyone noticed. [Anton Zaides's engineering rules](/reading/2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering) distill this into heuristics earned from real incidents: roll back before debugging, treat every external dependency as a future outage. [Colin Breck's analysis](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter) adds a counterintuitive constraint — attention thresholds, discrete capacity increments, and pipeline backpressure mean that even order-of-magnitude performance improvements often fail to change real outcomes.

Observability is the mechanism that makes production legible. [SigNoz's guide](/reading/2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code) covers span anatomy, critical-path analysis, and N+1 staircase patterns as tools for reading traces in unfamiliar codebases. [LangChain's Harrison Chase](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) extends this for agentic systems: traces alone don't improve a system; attaching feedback signals to traces is what turns observability into a learning loop.

Testing strategy differs meaningfully by environment. [Currents's decision framework](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production) for Playwright makes the split explicit, identifying which flows belong in staging versus production and what the operational costs of each are. [Emphere's approach](/reading/2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people) goes further for high-stakes tools, using red runs that prove the system fails loudly rather than overclaiming certainty.

Infrastructure primitives matter more than they appear. [Marc Brooker's TCP_NODELAY post](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) argues Nagle's algorithm is obsolete in datacenter environments and that its interaction with delayed ACKs still silently kills latency. [Ivan Velichko's container walkthrough](/reading/2026-05/2026-05-04t231858-how-container-filesystem-works-building-a-docker-like) exposes the Linux primitives — mount namespaces, mount propagation, pivot_root — that underpin the container isolation most production stacks rely on without understanding.

At the application layer, [Linear's architecture](/reading/2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown) demonstrates how local-first IndexedDB sync, service worker precaching, and optimistic updates combine to produce near-instant perceived performance. [Anthropic's internal analytics stack](/reading/2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with) shows what it takes to push agentic workloads into production reliably: canonical datasets, a semantic layer, and curated skill docs that route the model to governed sources rather than free-searching a warehouse.
