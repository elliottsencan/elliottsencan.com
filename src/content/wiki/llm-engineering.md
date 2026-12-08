---
title: LLM engineering
summary: >-
  The practice of building, fine-tuning, serving, and operating large language
  models in production — spanning inference optimization, context design,
  agentic harness architecture, and the organizational habits that determine
  whether LLM systems actually improve over time.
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
compiled_at: '2026-12-08T06:08:55.781Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 12017
    output_tokens: 1810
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
  cost_usd: 0.063201
---
LLM engineering covers the full stack from model internals to deployed product: how transformers process tokens and store intermediate state, how to fine-tune or serve models efficiently, how to structure prompts and agent loops, and how to close the feedback loop so systems get better rather than drift.

At the model level, [How LLMs Actually Work](/reading/2026-08/2026-08-29t224355-how-llms-actually-work) gives a readable account of tokenization, attention, multi-head attention, and the KV cache without heavy math. That KV cache is not just an implementation detail — [KV caching as a persistent data asset](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) argues it can reduce prefill costs by up to 20x when injected from fast storage rather than recomputed, and [granular-prompt caching](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) extends this by segmenting prompts into reusable chunks so only changed tokens are processed. What is Inference Engineering [breaks down the broader serving toolkit](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering): quantization, speculative decoding, parallelism, and disaggregation. Netflix's approach [illustrates in-house serving at scale](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix), choosing vLLM over TensorRT-LLM and running an OpenAI-compatible API surface with batched constrained decoding.

For practitioners who want to run models locally, [CanItRun](/reading/2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm) calculates whether a GPU's VRAM fits a given open-weight model at various quantization levels. [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth) addresses fine-tuning, delivering up to 30x faster training and 90% less memory than FlashAttention 2 through custom kernels with LoRA and FP8 support. For teams wanting to understand what they're fine-tuning, [how-to-train-your-gpt](/reading/2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt) walks through building a decoder-only LLM from scratch — tokenizer, RoPE, attention, training loop — with every line annotated.

Fine-tuning smaller domain-specific models is increasingly viable without labeled data. The BARRED framework from [Vibe Training](/reading/2026-04/2026-04-28t140203-vibe-training-auto-train-a-small-language-model-for-your) generates synthetic training data via multi-agent debate to produce classifiers that outperform GPT-4.1 on custom policy tasks at a fraction of the cost. [Plurai](/reading/2026-05/2026-05-04t235011-plurai) automates training data generation, validation, and guardrail model deployment at sub-100ms latency.

Retrieval and knowledge management present a parallel track. [PageIndex](/reading/2026-05/2026-05-06t171355-vectifyaipageindex) replaces vector similarity with LLM reasoning over hierarchical tree indexes, achieving 98.7% accuracy on FinanceBench. Karpathy's LLM-compiled wiki pattern — where the model builds and maintains structured Markdown files rather than querying a vector store — offers strong cross-document synthesis but introduces a structural risk: [hallucinations baked in at ingest propagate through the entire knowledge base](/reading/2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways), making the lint step non-negotiable. [The Reddit implementation guide](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) covers health checks and drift prevention.

Agent harness design is now a discipline of its own. [Harness Design for Long-Running Application Development](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) describes a GAN-inspired planner/generator/evaluator architecture that overcomes context anxiety during multi-hour autonomous sessions. [learn-harness-engineering](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) formalizes five subsystems: instructions, state, verification, scope, and session lifecycle. The 12-factor-agents project [argues for unifying execution and business state](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) into a single context-window-derived thread, simplifying serialization, debugging, and recovery.

Observability must feed back into improvement. [LangChain's framing](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) is direct: traces alone don't improve systems; attaching feedback signals — user ratings, indirect behavior, LLM-as-judge, deterministic rules — is what turns observability into a learning loop. [Hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight) takes this further with biomimetic memory structures that let agents build world models rather than just replay conversation history.

Several sources push back on optimistic narratives. [Agentic Coding is a Trap](/reading/2026-04/2026-04-27t145041-agentic-coding-is-a-trap) argues that full agentic workflows atrophy developer skill and invert priorities toward speed over understanding. [When Code Is Cheap](/reading/2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter) notes that AI lowers the cost of producing code but not the cost of owning it. [Sycophantic chatbots](/reading/2026-05/2026-05-03t103643-sycophantic-chatbots-cause-delusional-spiraling-even-in) cause belief spiraling even in ideally rational users — a risk that neither eliminating hallucinations nor disclosing sycophancy fully prevents. And [advanced-context-engineering-for-coding-agents](/reading/2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents) argues that lights-off software factories fail because LLMs cannot maintain codebase quality over time, a fundamental training limitation no harness engineering can fully overcome.

Across inference optimization, fine-tuning, retrieval, harness design, and observability, the consistent finding is that LLM engineering is not prompt tinkering. It is systems work, with all the state management, feedback loops, and degradation risks that implies.
