---
title: AI infrastructure
summary: >-
  The hardware, serving systems, routing layers, caching strategies, and
  governance tooling that make AI models operable at scale, from KV cache
  optimization to agent credential management.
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
compiled_at: '2026-12-08T06:01:17.503Z'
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
AI infrastructure spans everything below the model weights: the compute layer that runs inference, the caching systems that make it economical, the routing layers that direct traffic, and the governance tooling that keeps agents operating safely inside enterprise boundaries.

On the serving side, the dominant shift is toward purpose-built inference stacks rather than general cloud primitives. Netflix built its LLM serving stack in-house around vLLM rather than TensorRT-LLM, exposing an OpenAI-compatible API surface and running batched constrained decoding at scale [in-house-llm-serving-at-netflix](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix). The underlying mechanics of inference, including KV caching, speculative decoding, quantization, and prefill/decode disaggregation, are themselves a maturing discipline: Gergely Orosz's interview with a Baseten engineer frames "inference engineering" as a distinct specialty that organizations begin investing in once their serving costs become visible [what-is-inference-engineering](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering).

KV caching has attracted particular attention as a cost lever. Everpure's Pure KVA persists attention states across sessions on NFS and S3, claiming up to 20x faster inference by injecting cached states via RDMA rather than recomputing them [20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs](/reading/2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs). Their granular-prompt caching variant segments prompts into reusable chunks via metadata pointers so only changed tokens are processed, reducing time-to-first-token in RAG workflows [maximizing-llm-efficiency-granular-prompt-caching-with-pure](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure).

Routing is becoming its own layer. DigitalOcean's Inference Router uses a 30B mixture-of-experts model to match each request to the best-fit model for cost, latency, or quality [how-we-built-digitalocean-inference-router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router). The companion Arch-Router paper proposes a lighter 1.5B preference-aligned routing model that maps queries to user-defined domains without retraining when new models are added [arch-router-aligning-llm-routing-with-human-preferences](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences).

Above the serving layer sits governance. The case for an AI control plane, as Speakeasy lays it out, is that enterprises need a unified layer for identity, policy enforcement, tool routing, and observability across every agent and system [ai-control-plane-architecture-and-vendors](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors). MCP fits into this picture as an auditable proxy between agents and the resources they are allowed to touch, with its real value being enterprise governance rather than developer convenience [no-mcp-is-definitely-not-dead-the-nsa-agrees](/reading/2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees). Credential handling for local agents is addressed by Latchkey, which keeps API tokens encrypted on-device so agents can authenticate against external services without ever handling raw credentials [latchkey-credential-layer-for-local-ai-agents](/reading/2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents).

At the furthest edge of infrastructure planning, a16z frames orbital data centers and Starlink connectivity as the physical substrate for AI compute [spacex-and-the-sentient-sun](/reading/2026-06/2026-06-21t231454-spacex-and-the-sentient-sun), while the AI 2040 scenario treats compute control itself as a geopolitical lever capable of enforcing coordinated scaling limits between nations [ai-2040-plan-a](/reading/2026-07/2026-07-09t161342-ai-2040-plan-a). The practical ceiling on all of this is pricing: a 75x spread between the cheapest and most expensive frontier models means infrastructure choices now directly determine margin [the-ai-model-pricing-war-is-here-and-your-margins-depend-on](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on).
