---
title: LLM inference
summary: >-
  The mechanics, tooling, and economics of running language models at inference
  time, from VRAM budgeting and quantization on local hardware to KV caching,
  speculative decoding, and intelligent routing at enterprise scale.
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
aliases:
  - machine-learning
compiled_at: '2026-12-29T01:40:51.482Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5814
    output_tokens: 1463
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
  cost_usd: 0.039387
---
LLM inference is the process of generating tokens from a trained model in response to a prompt. It sits downstream of training and fine-tuning but consumes the majority of compute costs in production, making efficiency the central engineering concern.

At the hardware level, the first question is whether a model fits at all. [CanItRun](/reading/2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm) models this concretely, estimating VRAM requirements from model weights, KV cache size, and activation overhead, and showing which quantization levels make a given model viable on a given GPU. Quantization is one of the primary levers inference engineers reach for: reducing numerical precision trades a small quality hit for dramatically lower memory footprint and higher throughput. [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth) pushes further, using custom CUDA kernels to deliver up to 30x faster throughput and 90% less memory than FlashAttention 2 for local inference and fine-tuning.

For practitioners running models locally, the tooling ecosystem is contested. [oobabooga/textgen](/reading/2026-05/2026-05-05t071908-oobaboogatextgen) provides a fully offline web UI with an OpenAI-compatible API over GGUF/llama.cpp and multiple backends. [Zack Reed](/reading/2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio) documents routing Claude Code's API calls to LM Studio, surfacing practical gotchas like whitespace injection in long URLs. [Zetaphor](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama) argues Ollama has drifted from its local-first roots toward a VC-driven cloud pivot while shipping inferior inference performance relative to llama.cpp directly.

At the architecture level, the KV cache is the most consequential data structure in inference. [0xkato](/reading/2026-08/2026-08-29t224355-how-llms-actually-work) explains how attention states are stored and reused across token generation steps. Everpure Engineering extends this into a persistent, shared infrastructure concern: [prefill costs can drop 20x](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) when KV states are injected from fast storage via RDMA rather than recomputed, and [granular-prompt caching](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) segments prompts into reusable chunks so only changed tokens are processed. [Pure Storage's KVA](/reading/2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs) persists attention states to NFS and S3, claiming 20x faster inference over standard Ethernet.

Token volume itself is a cost lever. [headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs and RAG chunks before they reach the model, claiming 60-95% token reductions. [Przemek Mroczek](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) pushes back on similar claims from RTK, arguing the reported savings are vanity metrics that strip only Bash output and introduce silent data-loss risk without task-accuracy benchmarks to justify the trade-off.

At scale, inference engineering encompasses quantization, speculative decoding, parallelism, disaggregation, and caching, as [Philip Kiely via The Pragmatic Engineer](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering) outlines. [Netflix](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix) chose vLLM over TensorRT-LLM for in-house serving, building an OpenAI-compatible API surface with batched constrained decoding. At the routing layer, [DigitalOcean's Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B MoE model to match requests to the best-fit model for cost, latency, or quality, while [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) achieves the same with a compact 1.5B model aligned to user-defined preferences.

Economically, inference costs have collapsed: [a 75x pricing gap](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on) now separates cheap and premium frontier models, reshaping what product margins are possible. Reasoning-effort controls add another dimension: [benchmarking Claude Opus 4.7](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning) across five effort levels finds a non-monotonic curve where medium effort beats higher settings on both quality and cost, suggesting that more compute at inference time does not reliably improve output.
