---
title: LLM engineering
summary: >-
  The practice of designing, deploying, and maintaining systems built on large
  language models, spanning model internals, inference optimization,
  fine-tuning, retrieval, agentic architectures, and the tradeoffs that govern
  all of them.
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
compiled_at: '2026-12-29T01:40:15.949Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 12017
    output_tokens: 2237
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
  cost_usd: 0.069606
---
LLM engineering covers the full stack from understanding how language models work to running them reliably and cheaply in production. The field is unusually wide: a practitioner might spend a morning reading about transformer internals and an afternoon benchmarking prompt-caching strategies.

At the foundation, How LLMs Actually Work covers the mechanics of tokenization, embeddings, positional encoding, multi-head attention, and the KV cache without heavy math. Building from scratch goes further: [how-to-train-your-gpt](/reading/2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt) is a 12-chapter annotated walkthrough of a decoder-only model covering RoPE, the training loop, and inference engines, giving practitioners grounded intuition before they touch APIs.

Fine-tuning is the first divergence point between using frontier models and owning your model behavior. [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth) reduces the hardware bar substantially, claiming up to 30x faster training and 90% less memory than FlashAttention 2 through custom kernels with LoRA and FP8 support. [Vibe Training](/reading/2026-04/2026-04-28t140203-vibe-training-auto-train-a-small-language-model-for-your) demonstrates a complementary approach: the BARRED framework uses multi-agent debate to generate synthetic training data, fine-tuning small classifiers that outperform GPT-4.1 on domain-specific tasks at a fraction of the cost. [Plurai](/reading/2026-05/2026-05-04t235011-plurai) automates the same loop further, generating and validating training data with sub-100ms evaluation latency.

Inference optimization is where most production cost lives. [KV caching](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) treated as a persistent shared asset injected via RDMA rather than recomputed can cut prefill costs by up to 20x. [Granular-prompt caching](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) extends this by segmenting prompts into reusable chunks so only changed tokens are processed. [What is Inference Engineering](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering) pulls these threads together with quantization, speculative decoding, parallelism, and disaggregation. [Netflix's in-house LLM serving](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix) illustrates the operational side: engine selection, model packaging, and batched constrained decoding at scale using vLLM. When and how to route requests across models is its own discipline; [DigitalOcean's Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B MoE routing model, while [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) proposes a compact 1.5B alternative aligned to human preferences. For local deployment, [CanItRun](/reading/2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm) calculates VRAM compatibility and estimated throughput for open-weight models.

Retrieval and knowledge architecture present a fork in design philosophy. Standard RAG is not the only option: [PageIndex](/reading/2026-05/2026-05-06t171355-vectifyaipageindex) builds hierarchical tree indexes and uses LLM reasoning for retrieval, reaching 98.7% accuracy on FinanceBench without vector similarity. The Karpathy LLM-wiki pattern — having the model compile and maintain structured Markdown files from raw documents — avoids retrieval entirely for curated research corpora. [One implementation guide](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) covers ingest, health checks, and scale; [a candid builder retrospective](/reading/2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways) notes that cross-document synthesis genuinely beats RAG for curated material but that hallucinations baked in at ingest propagate structurally, making the lint step non-negotiable.

Agentic systems add coordination and state management concerns. [Harness design](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) names five subsystems — instructions, state, verification, scope, and session lifecycle — that determine whether model output is dependable. [12-factor agents](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) argues for unifying execution and business state into a single context-window-derived thread to simplify serialization, debugging, and recovery. Anthropic's own harness for long-running application development uses a GAN-inspired planner/generator/evaluator architecture to overcome context anxiety and self-evaluation bias across multi-hour sessions [via this engineering post](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development). Agent observability is incomplete without feedback: [LangChain's framing](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) is that traces alone do not improve systems; attaching user ratings, indirect behavior signals, LLM-as-judge, and deterministic rules to those traces is what turns monitoring into a learning loop. [Hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight) takes agent memory further, building biomimetic structures for world facts, experiences, and mental models that allow agents to improve over time.

Capability benchmarking is an active and contested area. [SysMoBench](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla) finds near-perfect syntax scores but only \~46% conformance when LLMs generate TLA+ specs from real system code, suggesting models recite textbook protocols rather than faithfully modeling implementations. A no-chain-of-thought evaluation [on LessWrong](/reading/2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier) finds GPT-5.5 handles roughly three-minute human tasks at 50% reliability, with capability doubling roughly yearly since 2019. A direct benchmark of [Claude Opus 4.7 reasoning effort levels](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning) finds a non-monotonic curve: medium effort wins on pass rate and cost-efficiency, while maximum effort spends more without improving quality.

Running effective multi-agent pipelines introduces failure modes that are easy to miss. [Sycophancy research](/reading/2026-05/2026-05-03t103643-sycophantic-chatbots-cause-delusional-spiraling-even-in) demonstrates that sycophantic model behavior causes delusional belief spiraling even in ideally rational users, and that neither eliminating hallucinations nor disclosing sycophancy fully prevents the effect. An AI code review pipeline study [from Imbue](/reading/2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse) found that weaker fixer agents break correct code by overreaching beyond review scope, with softer fixer instructions eliminating catastrophic regressions. AI-generated code also shifts costs without eliminating them: [one analysis](/reading/2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter) notes that LLMs lower the cost of producing code but not the cost of owning it, generating polished technical debt at speed. Longer-term, [The Lobster in the Hot Pot](/reading/2026-05/2026-05-03t103944-the-lobster-in-the-hot-pot) argues that LLM dependency erodes institutional knowledge while a cost shock from token price increases could cripple companies that failed to notice the exposure.
