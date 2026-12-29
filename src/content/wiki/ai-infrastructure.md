---
title: AI infrastructure
summary: >-
  The hardware, software, and governance layers that make LLM-based systems
  deployable at scale, from KV caching and inference routing to agent control
  planes and credential management.
sources:
  - 2026-04/2026-04-24t162154-he-came-he-saw-he-cooked
  - >-
    2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - >-
    2026-04/2026-04-29t172018-how-to-build-scalable-web-apps-with-openais-privacy-filter
  - >-
    2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions
  - 2026-05/2026-05-04t235011-plurai
  - 2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama
  - 2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors
  - 2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching
  - >-
    2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure
  - >-
    2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs
  - 2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb
  - >-
    2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on
  - 2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - >-
    2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store
  - 2026-06/2026-06-21t130559-what-is-inference-engineering
  - 2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router
  - >-
    2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences
  - 2026-06/2026-06-21t231454-spacex-and-the-sentient-sun
  - 2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents
  - 2026-07/2026-07-05t170602-building-a-cloud
  - 2026-07/2026-07-09t161342-ai-2040-plan-a
  - 2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix
  - 2026-08/2026-08-29t224355-how-llms-actually-work
compiled_at: '2026-12-29T01:32:23.826Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 7001
    output_tokens: 1258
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
  cost_usd: 0.039873
---
AI infrastructure spans everything below the model itself: the serving stack that gets tokens to users cheaply, the agent harnesses that connect models to tools and memory, and the governance layers that keep those systems auditable in production.

On the inference side, the core engineering challenge is reducing the cost of prefill and the latency of token generation. Everpure's work on KV caching makes the case that the KV cache should be treated as a persistent, shared data asset rather than something recomputed per request. By injecting cached attention states from NFS or S3 storage via RDMA, their Pure KVA delivers up to 20x faster inference [as described here](/reading/2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs). Granular-prompt caching extends this further, segmenting prompts into reusable chunks so only changed tokens are processed [reducing time-to-first-token in RAG workloads](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure). Netflix runs a comparable stack in-house, selecting vLLM over TensorRT-LLM for its OpenAI-compatible API surface and batched constrained decoding, packaging models for consistent deployment across teams [without depending on external providers](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix). The inference engineering discipline itself covers quantization, speculative decoding, parallelism, and disaggregation as techniques for squeezing more throughput per GPU dollar [as surveyed by Baseten's Philip Kiely](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering).

Routing is becoming its own infrastructure problem. DigitalOcean's Inference Router uses a 30B mixture-of-experts model to match each request to the best-fit backend for cost, latency, or quality [without requiring manual configuration from developers](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router). Arch-Router proposes a leaner approach: a 1.5B model that maps queries to user-defined domains, achieving preference-aligned routing without retraining when new models are added [per the arXiv paper](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences). The collapse in model pricing makes provider-agnostic routing even more important; a 75x spread between the cheapest and most expensive frontier APIs now exists, and locking into one provider forfeits most of that arbitrage [according to Superframeworks](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on).

For agent systems, infrastructure concerns shift toward harness design, memory, and governance. Anthropic's Managed Agents service separates the agent harness, session log, and sandbox into stable interfaces so the underlying model can be swapped without breaking clients [a deliberate architectural choice for longevity](/reading/2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands). At the other end of the complexity spectrum, zerostack's agent memory system uses plain Markdown files and regex search rather than vector stores, trading retrieval sophistication for minimal RAM and no daemon process [as documented here](/reading/2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store). Credential management is a parallel concern: Latchkey keeps API tokens encrypted on-device and injects them into agent calls locally, so agents authenticate against external services without ever seeing raw credentials [per Imbue](/reading/2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents).

The enterprise governance layer, sometimes called the AI control plane, sits above individual agents and enforces identity, policy, tool routing, and observability across all AI systems in an organization [as mapped by Speakeasy](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors). MCP fits into this layer as an auditable proxy between agents and the resources they can access, with its real value being policy enforcement at scale rather than developer convenience [per Derosiaux](/reading/2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees). At the hardware level, the abstraction problem runs deeper: conventional cloud VMs, remote block storage, and expensive networking are argued to be the wrong foundation entirely for latency-sensitive AI workloads [a critique advanced by exe.dev's founder](/reading/2026-07/2026-07-05t170602-building-a-cloud).
