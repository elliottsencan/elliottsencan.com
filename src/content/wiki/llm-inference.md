---
title: LLM inference
summary: >-
  LLM inference covers the full stack of running language models at serving
  time: memory layout, quantization, caching, batching, routing, and cost — from
  single-GPU local setups to distributed enterprise deployments.
sources:
  - 2026-04/2026-04-24t093356-unsloth
  - >-
    2026-04/2026-04-28t140203-vibe-training-auto-train-a-small-language-model-for-your
  - 2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm
  - 2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama
  - 2026-05/2026-05-05t071908-oobaboogatextgen
  - 2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt
  - 2026-05/2026-05-10t213609-raiyanyahyahow-to-train-your-gpt
  - >-
    2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio
  - >-
    2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning
  - 2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching
  - >-
    2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure
  - >-
    2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs
  - >-
    2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on
  - >-
    2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier
  - 2026-06/2026-06-20t145835-chopratejasheadroom
  - 2026-06/2026-06-21t130559-what-is-inference-engineering
  - 2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router
  - >-
    2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences
  - >-
    2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk
  - 2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix
  - 2026-08/2026-08-29t224355-how-llms-actually-work
compiled_at: '2026-12-08T06:09:30.605Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5814
    output_tokens: 1473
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
  cost_usd: 0.039537
---
Inference is the runtime half of the LLM lifecycle. Training produces weights; inference is everything that happens when those weights generate tokens. The gap between those two phases conceals an enormous amount of engineering.

At the hardware level, the first question is whether a given GPU can even hold the model. [CanItRun](/reading/2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm) makes this concrete: VRAM consumption is a function of model weights, KV cache size, and activation overhead, and the compatible quantization level determines what tokens-per-second are realistic. Quantization appears throughout the inference stack as the primary lever for fitting larger models into smaller memory budgets; [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth) pushes this further with custom kernels that claim up to 90% less memory than FlashAttention 2 while accelerating both training and inference.

The KV cache is the central data structure of inference. During a forward pass, attention key and value tensors are computed once and reused across subsequent tokens. [How LLMs Actually Work](/reading/2026-08/2026-08-29t224355-how-llms-actually-work) explains this mechanism clearly without heavy math. The engineering implication is that those cached states are valuable, and recomputing them from scratch on every request wastes GPU cycles. Everpure's work takes this further: [treating the KV cache as a persistent shared asset](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) injected via RDMA rather than recomputed can cut prefill costs by up to 20x. Their [Pure KVA product](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) extends this to granular-prompt caching, segmenting prompts into reusable chunks keyed by metadata pointers so only changed tokens are processed. A related implementation stores [attention states on NFS and S3](/reading/2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs) and claims 20x faster inference over standard Ethernet.

Token count is the other cost variable. Compressing context before it reaches the model can reduce token usage by 60-95% according to [headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom), though a [skeptical counter-read](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) of similar compression tooling notes that savings metrics often measure stripped output rather than task accuracy, and silent data loss in agent pipelines is a real risk.

At a system level, inference engineering has become its own discipline. [Philip Kiely's breakdown](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering) covers quantization, speculative decoding, caching, parallelism, and prefill/decode disaggregation as the canonical technique set. Netflix's [in-house serving stack](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix) illustrates what this looks like in production: vLLM over TensorRT-LLM for engine selection, OpenAI-compatible API surface, and batched constrained decoding.

Routing across models is an emerging layer on top of serving. DigitalOcean's [Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B MoE model to match each request to the best-fit model for cost, latency, or quality. [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) proposes a 1.5B alternative that aligns routing with user-defined preferences without retraining as new models are added.

Cost pressure is real. A [75x spread between cheapest and most expensive frontier APIs](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on) makes provider-agnostic architecture essential. Locally-served models are one alternative, but tooling choices matter: [a critical read on Ollama](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama) argues it ships inferior inference performance relative to raw llama.cpp and has drifted toward a VC-driven cloud model. [oobabooga/textgen](/reading/2026-05/2026-05-05t071908-oobaboogatextgen) and [LM Studio](/reading/2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio) offer local-first alternatives with OpenAI-compatible APIs that can back existing tooling like Claude Code.

Reasoning effort adds another axis. [Benchmarking Claude Opus 4.7](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning) across five effort levels finds a non-monotonic curve: medium effort wins on pass rate and cost-efficiency, while maximum effort spends more without improving quality. More compute at inference time does not reliably produce better outputs.
