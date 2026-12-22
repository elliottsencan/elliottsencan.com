---
title: LLM inference
summary: >-
  LLM inference covers the full stack of serving model outputs efficiently —
  from quantization and KV caching to routing and local hardware constraints —
  with cost and latency as the central engineering tensions.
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
compiled_at: '2026-12-22T00:14:28.090Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5814
    output_tokens: 1450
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
  cost_usd: 0.039192
---
Inference is the runtime half of large language models: the process of generating tokens given a prompt, using a trained model's weights. While training gets more academic attention, inference is where most of the engineering happens in production, and where cost pressure is most acute.

At the hardware layer, the question is whether a given GPU can even fit a model in VRAM. [CanItRun](/reading/2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm) makes this concrete, calculating compatible quantization levels and estimated tokens-per-second from model weights, KV cache, and activation overhead. Quantization is one of the primary levers: reducing weight precision shrinks memory requirements at some quality cost. [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth) pushes this further with custom kernels that claim up to 30x faster training and 90% less memory than FlashAttention 2, covering FP8 and LoRA configurations.

The KV cache is the other major lever. Rather than recomputing attention states for every request, caching retains them across calls. [Everpure's KV caching post](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) argues for treating the KV cache as a persistent shared asset injected via RDMA, cutting prefill costs by up to 20x. [Pure KVA](/reading/2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs) extends this to NFS and S3 storage, persisting attention states across sessions without changing model architecture. Granular-prompt caching goes further: [Pure KVA's segmentation approach](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) processes only changed tokens, reducing time-to-first-token for RAG workloads.

Token count is itself a cost axis. [Headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs and RAG chunks before they reach the model, claiming 60-95% token reduction. That figure is contested territory: [a skeptical take on RTK](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) argues that similar compression claims are vanity metrics — stripping Bash output and counting tokens saved says nothing about task accuracy, and silent data loss in agent pipelines is a real risk.

Philip Kiely's overview via [The Pragmatic Engineer](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering) names the canonical technique set: quantization, speculative decoding, caching, parallelism, and prefill/decode disaggregation. Netflix's production writeup [details their serving stack](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix), choosing vLLM over TensorRT-LLM for engine flexibility, with batched constrained decoding at scale.

Routing across models is an emerging inference layer. [DigitalOcean's Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B MoE model to match requests to the best-fit model for cost, latency, or quality. [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) proposes a 1.5B preference-aligned routing model that maps queries to user-defined domains without retraining as new models appear.

On the cost side, [a 2026 pricing survey](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on) documents a 75x spread between cheapest and most expensive frontier models, arguing for provider-agnostic architecture from day one. Reasoning effort is also a cost dial: a [benchmark of Claude Opus 4.7](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning) finds a non-monotonic curve where medium effort beats high, xhigh, and max on both quality and cost across 29 real tasks.

Locally, tools like [oobabooga/textgen](/reading/2026-05/2026-05-05t071908-oobaboogatextgen) and LM Studio provide GGUF/llama.cpp backends with OpenAI-compatible APIs, letting developers [redirect cloud API calls to local models](/reading/2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio). Ollama is widely used for this but [a critical post](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama) argues it ships inferior inference performance relative to raw llama.cpp and obscures that dependency.

The mechanics underneath — how tokens are generated step by step through the transformer, using the KV cache to avoid recomputation — are covered accessibly in [a walkthrough of LLM internals](/reading/2026-08/2026-08-29t224355-how-llms-actually-work).
