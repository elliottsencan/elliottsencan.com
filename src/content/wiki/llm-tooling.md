---
title: LLM tooling
summary: >-
  The ecosystem of tools, runtimes, and infrastructure layers built around large
  language models, covering local inference runners, MCP servers, context
  management, knowledge organization, and provider-agnostic API design.
sources:
  - 2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit
  - 2026-04/2026-04-30t231435-mintlify
  - 2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base
  - 2026-04/2026-04-30t232126-lostwarriorknowledge-base
  - 2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama
  - 2026-05/2026-05-05t071908-oobaboogatextgen
  - 2026-05/2026-05-14t222554-piyush-mishra-00helply
  - >-
    2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box
  - 2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb
  - >-
    2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on
  - >-
    2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for
  - 2026-06/2026-06-20t145835-chopratejasheadroom
  - 2026-08/2026-08-10t220951-gvzdvclaudish-to-english
compiled_at: '2026-12-22T00:15:24.654Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4372
    output_tokens: 1071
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
  cost_usd: 0.029181
---
LLM tooling is the layer between raw model inference and working software. It spans local runners, protocol adapters, context-shaping utilities, and knowledge-organization schemes, each solving a different friction point in building with language models.

On the inference side, two distinct philosophies have emerged. [oobabooga/textgen](/reading/2026-05/2026-05-05t071908-oobaboogatextgen) packages a fully offline web UI with an OpenAI-compatible API, multiple backends including llama.cpp, tool-calling, LoRA fine-tuning, and MCP support. [Friends Don't Let Friends Use Ollama](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama) argues that Ollama obscures its llama.cpp dependency, ships inferior inference performance, and is pivoting toward a closed-source cloud product, suggesting that convenience wrappers carry real long-term costs.

MCP has become a connective tissue across the stack. [Databricks Solutions/ai-dev-kit](/reading/2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit) ships Databricks expertise to coding assistants through an MCP server combined with markdown skills and a Python core library. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) uses an MCP server to deliver wavelet-transformed, multi-resolution code views that cut token usage without language-specific parsers. Anthropic's [MCPB guide](/reading/2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb) standardizes local MCP server distribution as single-click bundles for Claude Desktop.

Context and token efficiency is a recurring concern. [Headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs, logs, and RAG chunks before they reach the model, claiming 60-95% token reduction. The LLM-compiled wiki pattern described in [How to Implement Karpathy's LLM Knowledge Base](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) has models ingest documents and maintain structured Markdown files, avoiding RAG entirely at scale. [LostWarrior/knowledge-base](/reading/2026-04/2026-04-30t232126-lostwarriorknowledge-base) takes a similar approach with a zero-dependency bash CLI that generates tiered INDEX.md and manifest.json files so agents navigate context without excess token burn.

Provider-agnostic design recurs as practical advice. [The AI Model Pricing War](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on) documents a 75x spread between cheapest and most expensive frontier models, recommending building against abstracted provider interfaces from day one. [Helply](/reading/2026-05/2026-05-14t222554-piyush-mishra-00helply) demonstrates this in practice, routing between cloud providers and local backends interchangeably. [Mintlify](/reading/2026-04/2026-04-30t231435-mintlify) extends the pattern to documentation, serving knowledge simultaneously to human readers and LLM agents via llms.txt and MCP.

Security is an underexamined dimension. [Claude Code sandboxing](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box) makes the case that agentic coding tools need container isolation to prevent credential leaks and production data loss, even when running in full auto-approve mode. The claudish-to-english plugin sits at the opposite end of the concern spectrum, using a local Ollama instance purely to rewrite assistant output into plain language.
