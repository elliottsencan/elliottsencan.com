---
title: LLM engineering
summary: >-
  The practice of building, optimizing, and operating large language model
  systems in production, spanning fine-tuning, inference efficiency, retrieval,
  harness design, agent architecture, and the craft decisions that separate
  working systems from reliable ones.
sources:
  - 2026-04/2026-04-24t093356-unsloth
  - 2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat
  - 2026-04/2026-04-27t145041-agentic-coding-is-a-trap
  - >-
    2026-04/2026-04-28t140203-vibe-training-auto-train-a-small-language-model-for-your
  - 2026-04/2026-04-29t171532-vision-language-models-better-faster-stronger
  - >-
    2026-04/2026-04-29t172018-how-to-build-scalable-web-apps-with-openais-privacy-filter
  - 2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm
  - 2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base
  - 2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways
  - >-
    2026-05/2026-05-01t104137-harness-design-for-long-running-application-development
  - >-
    2026-05/2026-05-03t103643-sycophantic-chatbots-cause-delusional-spiraling-even-in
  - 2026-05/2026-05-03t103944-the-lobster-in-the-hot-pot
  - 2026-05/2026-05-03t173422-vectorize-iohindsight
  - 2026-05/2026-05-04t235011-plurai
  - 2026-05/2026-05-06t171355-vectifyaipageindex
  - 2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt
  - 2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla
  - >-
    2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning
  - 2026-05/2026-05-10t213609-raiyanyahyahow-to-train-your-gpt
  - >-
    2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio
  - >-
    2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning
  - 2026-05/2026-05-17t204925-why-most-developers-cant-use-ai-effectively
  - 2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering
  - 2026-05/2026-05-19t174452-humanlayer12-factor-agents
  - 2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching
  - >-
    2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure
  - 2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - 2026-06/2026-06-04t194244-inside-openais-in-house-data-agent
  - >-
    2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - >-
    2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier
  - 2026-06/2026-06-13t083401-sgupai-fable5md
  - 2026-06/2026-06-17t124905-the-competitive-moat-that-ai-cant-replicate
  - >-
    2026-06/2026-06-20t053342-if-llms-have-human-like-attributes-then-so-does-age-of
  - 2026-06/2026-06-21t130559-what-is-inference-engineering
  - 2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router
  - >-
    2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences
  - 2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse
  - 2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades
  - >-
    2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents
  - 2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix
  - 2026-08/2026-08-03t025839-dont-be-a-meat-proxy
  - 2026-08/2026-08-29t224355-how-llms-actually-work
aliases:
  - machine-learning
compiled_at: '2026-12-01T08:30:17.527Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 12017
    output_tokens: 1890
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
  cost_usd: 0.064401
---
LLM engineering covers the full stack from model training to production deployment, and the sources here trace nearly every layer of it.

At the model layer, the fundamentals matter. [How to Train Your GPT](/reading/2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt) walks through building a decoder-only transformer from scratch, tokenization through inference, covering the internals that inform every architectural decision above. [How LLMs Actually Work](/reading/2026-08/2026-08-29t224355-how-llms-actually-work) complements this with a readable treatment of attention, positional encoding, and the KV cache. That cache is not just an implementation detail: [KV caching as a persistent data asset](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) argues it can reduce prefill costs by up to 20x when injected via RDMA rather than recomputed, and [granular-prompt caching](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) extends this further by segmenting prompts into reusable chunks so only changed tokens are processed.

Fine-tuning sits adjacent to pretraining. [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth) delivers up to 30x faster training and 90% less memory than FlashAttention 2 via custom kernels with LoRA and FP8 support, making local fine-tuning practical. The BARRED framework described in [Vibe Training](/reading/2026-04/2026-04-28t140203-vibe-training-auto-train-a-small-language-model-for-your) generates synthetic training data through multi-agent debate to fine-tune small domain-specific classifiers that outperform GPT-4.1 on custom policy tasks at a fraction of the cost. [Plurai](/reading/2026-05/2026-05-04t235011-plurai) automates that pipeline further, auto-generating training data and deploying evaluation models with sub-100ms latency.

Inference engineering is maturing into its own discipline. [What is Inference Engineering](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering) outlines quantization, speculative decoding, caching, and disaggregation as the core techniques. [Netflix's in-house LLM serving stack](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix) shows what this looks like at scale, choosing vLLM over TensorRT-LLM for engine flexibility and constrained decoding. Routing is an active frontier: [DigitalOcean's Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B MoE model to match requests to models by cost, latency, or quality, while [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) proposes a 1.5B model that aligns routing with human preferences without retraining. For local runs, [CanItRun](/reading/2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm) makes VRAM-to-model compatibility calculable before you download anything.

Retrieval is not one pattern but several. [PageIndex](/reading/2026-05/2026-05-06t171355-vectifyaipageindex) replaces vector similarity with LLM-driven hierarchical tree indexing, reaching 98.7% on FinanceBench. The LLM-compiled wiki pattern, described in both [Karpathy's LLM Knowledge Base](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) and the [honest takeaways from building it](/reading/2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways), offers cross-document synthesis superior to RAG for curated research but introduces a structural risk: hallucinations baked in at ingest propagate through the knowledge base, making lint and health checks non-negotiable.

Harness and agent architecture are where most engineering complexity accumulates. [Harness Design for Long-Running Apps](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) describes a GAN-inspired planner/generator/evaluator architecture that overcomes context anxiety during multi-hour autonomous sessions. [12-factor-agents Factor 5](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) argues for unifying execution and business state in a single context-window thread to simplify serialization, debugging, and recovery. [learn-harness-engineering](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) names five harness subsystems, instructions through session lifecycle, as the difference between unreliable and dependable model output. Agent observability, per [LangChain's Harrison Chase](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning), requires attaching feedback signals to traces rather than treating traces alone as sufficient.

Capability benchmarking surfaces real limits. [SysMoBench](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla) finds near-perfect TLA+ syntax from frontier models but only \~46% conformance, revealing pattern recitation over faithful modeling. [Opus 4.7 reasoning effort benchmarks](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning) show a non-monotonic curve: medium effort wins on cost and pass rate while maximum effort wastes spend. [Task-completion time horizons](/reading/2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier) measure GPT-5.5 handling roughly three-minute human tasks at 50% reliability without chain-of-thought, doubling annually.

Craft and judgment run through the whole stack. [When Code Is Cheap](/reading/2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter) argues AI lowers production cost but not ownership cost, and that taste still determines whether generated code becomes debt. The [sgup Fable5 agent operating instructions](/reading/2026-06/2026-06-13t083401-sgupai-fable5md) formalize epistemic hygiene, scope safety, and rollback discipline as first-class concerns during long coding sessions. [Don't Be a Meat Proxy](/reading/2026-08/2026-08-03t025839-dont-be-a-meat-proxy) makes the case that relaying raw model output without synthesis shifts cognitive work onto recipients, undermining the value of the whole exercise.
