---
title: LLM inference
summary: >-
  LLM inference covers the full stack of running language models at serving
  time, from hardware constraints and quantization to KV caching, routing, and
  cost optimization, with active pressure from both local and cloud deployment
  contexts.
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
compiled_at: '2026-12-01T08:30:47.685Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5814
    output_tokens: 1315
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
  cost_usd: 0.037167
---
Inference is the phase where a trained model actually generates tokens. It sits downstream of training but dominates most of the engineering surface area for teams deploying LLMs in production. The mechanics are well-covered in [How LLMs Actually Work](/reading/2026-08/2026-08-29t224355-how-llms-actually-work): each forward pass through the transformer stack produces one token, attention states for prior tokens are stored in a KV cache to avoid recomputation, and the cost of a request scales with both context length and model size.

Hardware fit is a first-order constraint. [CanItRun](/reading/2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm) makes this concrete by calculating whether a GPU's VRAM can hold a given model's weights plus KV cache and activation overhead, surfacing compatible quantization levels and expected throughput. Quantization is one of several techniques that [What is Inference Engineering](/reading/2026-06/2026-06-21t130559-what-is-inference-engineering) groups alongside speculative decoding, caching, parallelism, and prefill/decode disaggregation as the core toolkit for faster, cheaper serving.

KV caching has become its own sub-discipline. [How to Cut LLM Inference Costs with KV Caching](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) argues for treating the cache as a persistent shared asset, injected via RDMA rather than recomputed per request, cutting prefill costs by up to 20x. Everpure's Pure KVA extends this further with granular-prompt caching, [segmenting prompts into reusable chunks](/reading/2026-05/2026-05-20t073144-maximizing-llm-efficiency-granular-prompt-caching-with-pure) so only changed tokens are processed, and [persisting attention states to NFS and S3](/reading/2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs) for up to 20x faster inference without architecture changes.

Token count also matters before the model runs. [headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs and RAG chunks upstream, claiming 60-95% token reduction. That figure is contested by adjacent skepticism about similar tools: [The Token Compression Illusion](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) notes that compression claims often lack task-accuracy benchmarks and can introduce silent data loss in agent pipelines.

Local inference has its own tooling ecosystem. [oobabooga/textgen](/reading/2026-05/2026-05-05t071908-oobaboogatextgen) offers a fully offline web UI with GGUF/llama.cpp support and an OpenAI-compatible API. [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth) targets both fine-tuning and local serving with custom kernels. [Zack Reed's walkthrough](/reading/2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio) demonstrates redirecting Claude Code's API calls to LM Studio. The [critique of Ollama](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama) illustrates the tradeoffs: convenience wrappers can obscure the underlying engine, ship inferior performance, and drift toward cloud lock-in.

At the cloud scale, routing across models is now a core problem. [DigitalOcean's Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B MoE model to match requests to the best-fit model for cost, latency, or quality. [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) proposes a compact 1.5B alternative that aligns routing with human preferences without retraining when new models are added. [Netflix](/reading/2026-08/2026-08-01t221438-in-house-llm-serving-at-netflix) chose to run the full serving stack in-house, selecting vLLM over TensorRT-LLM and building batched constrained decoding at scale.

Pricing pressure reshapes what inference choices are economically viable. A [75x gap between cheapest and most expensive frontier models](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on) has opened business models that were unprofitable a year ago, making provider-agnostic architecture a practical necessity rather than a theoretical preference.
