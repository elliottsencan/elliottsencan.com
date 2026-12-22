---
title: AI infrastructure
summary: >-
  The hardware, serving systems, caching layers, routing logic, and governance
  planes that turn raw model capabilities into reliable, cost-effective
  production deployments.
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
compiled_at: '2026-12-22T00:05:39.976Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 7001
    output_tokens: 1245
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
  cost_usd: 0.039678
---
AI infrastructure spans everything below the model weights and above the application: the compute platforms, serving engines, caching strategies, routing systems, identity and credential layers, and control planes that make LLMs usable at production scale.

On the compute side, the fundamentals matter. [How LLMs Actually Work](/reading/2026-08/2026-08-29t224355-how-llms-actually-work) grounds the discussion in transformer mechanics, explaining why the KV cache is not merely an optimization but a structural feature of how attention works. That cache becomes a first-class infrastructure concern once deployments scale: Everpure's engineering posts argue that persisting and sharing KV state across sessions, injected via RDMA from NFS or S3, can cut prefill costs by up to 20x and reduce time-to-first-token significantly, without changing model architecture [KV caching](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) [granular caching](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) [KVA on S3 and NFS](/reading/2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs).

Serving engines sit on top of that caching substrate. Netflix runs vLLM in-house over TensorRT-LLM, standardizing on an OpenAI-compatible API surface and batched constrained decoding to handle diverse internal workloads [Netflix LLM serving](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix). The inference engineering discipline more broadly covers quantization, speculative decoding, parallelism, and disaggregation as techniques for trading off latency, throughput, and cost [inference engineering](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering).

Routing adds another layer. DigitalOcean's Inference Router uses a 30B mixture-of-experts model to match each request to the best available model for cost, latency, or quality [DigitalOcean Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router). The Arch-Router paper proposes a lighter 1.5B preference-aligned approach that maps queries to user-defined domains without retraining as new models are added [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences). The collapse in model pricing documented across the ecosystem [AI pricing war](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on) makes provider-agnostic routing less optional: a 75x spread between cheapest and most expensive frontier APIs means infrastructure choices now directly determine margin.

For agents specifically, infrastructure concerns multiply. Anthropic's Managed Agents architecture separates the agent harness, session log, and sandbox into stable interfaces precisely so the serving layer can be swapped as models improve [Managed Agents](/reading/2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands). The AI control plane concept extends this to governance: a policy-aware proxy enforcing identity, tool routing, and observability across all agents touching enterprise resources [AI control plane](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors). Credential management is a distinct sub-problem; Latchkey solves it by encrypting API tokens on-device so agents authenticate without ever seeing raw credentials [Latchkey](/reading/2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents).

Not every infrastructure decision trends toward more. The zerostack memory design uses plain Markdown files and regex retrieval to avoid vector stores entirely, citing RAM constraints and provider neutrality as reasons to prefer the simpler option [zerostack memory](/reading/2026-06/2026-06-11t023157-memory-design-zerostack) [zerostack design walkthrough](/reading/2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store). The Ollama critique makes a parallel point about local inference: abstracting away llama.cpp introduced performance regressions and naming confusion that more direct tooling avoids [Ollama critique](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama). Infrastructure choices compound; picking the wrong abstraction early is costly to unwind.
