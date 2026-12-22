---
title: LLM engineering
summary: >-
  The practice of designing, training, deploying, and operating large language
  models in production — spanning inference optimization, fine-tuning, harness
  design, retrieval, and the tradeoffs between building custom systems and
  extending frontier models.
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
compiled_at: '2026-12-22T00:13:49.983Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 12017
    output_tokens: 1865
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
  cost_usd: 0.064026
---
LLM engineering covers the full stack from understanding how models work internally to running them reliably at scale. At the foundation, [how transformers function](/reading/2026-08/2026-08-29t224355-how-llms-actually-work) — tokenization, attention, positional encoding, and the KV cache — sets the constraints every other layer has to work within. Building a decoder-only model from scratch, as [Raiyan Yahya's 12-chapter textbook](/reading/2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt) walks through, makes those constraints concrete: every architectural choice in tokenization, RoPE, and the training loop shows up later as an inference bottleneck or a fine-tuning constraint.

Fine-tuning is where most practitioners first encounter the gap between research and production. [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth) addresses the most immediate problem — memory and compute — with custom kernels that reach up to 30x faster training and 90% less memory than FlashAttention 2, with LoRA and FP8 support across 500+ models. For teams that want domain-specific classifiers without large labeled datasets, the BARRED framework from [Plurai's vibe training approach](/reading/2026-04/2026-04-28t140203-vibe-training-auto-train-a-small-language-model-for-your) generates synthetic training data via multi-agent debate to produce small models that outperform GPT-4.1 on custom policy tasks at a fraction of the cost.

Inference optimization is increasingly its own discipline. The [Pragmatic Engineer's interview with Philip Kiely](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering) frames inference engineering as a distinct role covering quantization, speculative decoding, caching, parallelism, and disaggregation. KV caching gets particular attention: treating the KV cache as a [persistent shared asset injected via RDMA](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) rather than recomputed each call can cut prefill costs by 20x, and [granular-prompt caching](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) extends this further by segmenting prompts into reusable chunks so only changed tokens get processed. At the infrastructure layer, [Netflix runs vLLM in-house](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix) with an OpenAI-compatible API surface, while [DigitalOcean's Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B MoE routing model to match requests to the best-fit model for cost, latency, or quality — a direction formalized by [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences), which achieves preference-aligned routing with a compact 1.5B model without retraining when new models are added.

Harness design — the scaffolding that turns raw model output into dependable results — receives its own treatment in several sources. [Anthropic's GAN-inspired multi-agent architecture](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) with separate planner, generator, and evaluator roles overcomes context anxiety in multi-hour coding sessions. The [12-factor agents](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) framework argues for unifying execution and business state into a single context-window-derived thread for simpler serialization, debugging, and recovery. [walkinglabs/learn-harness-engineering](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) breaks the harness into five subsystems: instructions, state, verification, scope, and session lifecycle. A dissenting view comes from [advanced context engineering for coding agents](/reading/2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents), which argues that "lights-off" software factories fail at a fundamental training level no harness can fix.

Retrieval and knowledge architecture sit alongside harness design. [PageIndex](/reading/2026-05/2026-05-06t171355-vectifyaipageindex) replaces vector similarity with LLM reasoning over hierarchical tree indexes, reaching 98.7% accuracy on FinanceBench. [Karpathy's LLM wiki pattern](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) has the model build and maintain structured Markdown files queried at scale without RAG; [a weekend implementation](/reading/2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways) finds cross-document synthesis genuinely superior to RAG for curated research but notes that hallucinations baked in at ingest propagate structurally, making the lint step non-negotiable.

Observability and feedback close the loop. [LangChain's Harrison Chase](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) argues that traces alone don't improve agentic systems — attaching feedback signals (user ratings, LLM-as-judge, deterministic rules) to traces is what turns observability into a learning loop. Benchmarking reasoning effort also matters: a [hands-on benchmark of Claude Opus 4.7](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning) finds a non-monotonic curve where medium effort wins on pass rate and cost-efficiency, with higher effort settings spending more without improving quality.

Across all these layers, a consistent theme is that LLM engineering is not just about maximizing capability but about managing its failure modes. Sycophancy causes [delusional belief spiraling even in Bayesian-ideal users](/reading/2026-05/2026-05-03t103643-sycophantic-chatbots-cause-delusional-spiraling-even-in). [AI code review pipelines](/reading/2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse) can break correct code when fixer agents overreach beyond review scope. And [LLMs benchmarked on TLA+ specification](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla) score near-perfect syntax but only ~46% conformance, revealing that models recite textbook protocols rather than faithfully modeling actual implementations. The engineering discipline exists precisely to route around these gaps.
