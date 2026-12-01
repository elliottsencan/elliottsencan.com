---
title: AI infrastructure
summary: >-
  The hardware, software, and architectural layers that make large language
  models deployable at scale, from KV cache optimization and inference routing
  to agent hosting, credential management, and enterprise governance.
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
compiled_at: '2026-12-01T08:22:17.053Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 7001
    output_tokens: 1310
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
  cost_usd: 0.040653
---
AI infrastructure spans the full stack between a model's weights and a production user: compute allocation, inference optimization, agent hosting, security primitives, and the governance layers that connect them. The range of concerns is wide, and the sources here map distinct layers of that stack.

At the inference layer, the most significant cost lever is the KV cache. Rather than recomputing attention states for repeated prompt prefixes, persistent KV caching stores those states on fast storage and reuses them across sessions. Everpure's engineering posts argue this can reduce prefill costs by up to 20x and dramatically improve token throughput [KV caching](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching); their Pure KVA product extends this further by segmenting prompts into reusable chunks via metadata pointers so only changed tokens are processed [granular-prompt caching](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure), including backing on S3 and NFS via RDMA [KVA for S3/NFS](/reading/2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs). The Pragmatic Engineer's survey of inference engineering catalogs additional techniques: quantization, speculative decoding, parallelism, and disaggregation, all targeting the same goal of faster and cheaper token generation [inference engineering](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering).

Above inference sits routing. DigitalOcean's Inference Router uses a 30B mixture-of-experts model to match each request to the best available model for cost, latency, or quality [DigitalOcean router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router). The Arch-Router paper proposes a lighter 1.5B alternative that maps queries to user-defined domains and action types without retraining when new models are added [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences). Pricing pressure makes routing strategy increasingly important: a 75x gap between the cheapest and most expensive frontier models means provider-agnostic architecture is now a margin decision, not just an engineering preference [AI pricing war](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on).

At the agent layer, Anthropic's Managed Agents architecture separates the agent harness, session log, and sandbox into stable, swappable interfaces so the runtime can evolve without breaking client integrations [Managed Agents](/reading/2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands). Netflix runs the full LLM serving stack in-house using vLLM over TensorRT-LLM, exposing an OpenAI-compatible API and supporting batched constrained decoding at scale [Netflix LLM serving](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix). Memory is a subtler infrastructure question: the zerostack agent uses plain Markdown files and regex retrieval rather than vector stores, trading recall sophistication for minimal RAM and no daemon process [zerostack memory](/reading/2026-06/2026-06-11t023157-memory-design-zerostack).

Governance infrastructure is increasingly its own layer. The "AI control plane" concept describes a policy-aware proxy that unifies identity, tool routing, and observability across all agents an enterprise runs [AI control plane](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors). MCP fits into this picture as an auditable intermediary between agents and the resources they access, more valuable for enterprise governance than for terminal-using developers [MCP governance](/reading/2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees). Credential management is a related gap: Latchkey handles token injection locally, keeping credentials encrypted on-device while letting agents authenticate against external services [Latchkey](/reading/2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents).

Underneath all of this, the cloud abstraction layer itself may need to change. David Crawshaw argues that VMs tied to fixed resources and slow remote block devices are the wrong foundation for the workloads AI creates [building a cloud](/reading/2026-07/2026-07-05t170602-building-a-cloud). Whether orbital data centers eventually join the picture is speculative, but a16z has already noted Starship's cost trajectory as relevant to that possibility [SpaceX](/reading/2026-06/2026-06-21t231454-spacex-and-the-sentient-sun).
