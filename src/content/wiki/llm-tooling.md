---
title: LLM tooling
summary: >-
  The practical layer of software, servers, and packaging formats built around
  LLMs: local runners, MCP servers, context-management utilities, knowledge-base
  tools, and the infrastructure choices that determine cost, safety, and
  capability.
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
compiled_at: '2026-12-29T01:41:44.974Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4372
    output_tokens: 1104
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
  cost_usd: 0.029676
---
LLM tooling covers the growing ecosystem of software that wraps, extends, and connects large language models to real work. The sources here cluster around four concerns: how to run models locally, how to serve context efficiently, how to package integrations, and how to manage cost and risk.

On local inference, [oobabooga/textgen](/reading/2026-05/2026-05-05t071908-oobaboogatextgen) offers a fully offline web UI with GGUF/llama.cpp backends, tool-calling, LoRA fine-tuning, and MCP support. [Friends Don't Let Friends Use Ollama](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama) argues that Ollama obscures its llama.cpp dependency, ships inferior inference performance, and is drifting toward a closed-source cloud pivot, making alternatives worth evaluating. [Helply](/reading/2026-05/2026-05-14t222554-piyush-mishra-00helply) shows the other side: applications that treat local runners (Ollama, LM Studio) as optional backends alongside cloud APIs, keeping the product provider-agnostic.

Context management is becoming its own tooling category. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) applies Ricker wavelet transforms to source code, giving LLMs multi-resolution structural views without language-specific parsers. [Headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs, logs, and RAG chunks before they reach the model, claiming 60-95% token reduction. On the knowledge-base side, [LostWarrior/knowledge-base](/reading/2026-04/2026-04-30t232126-lostwarriorknowledge-base) organizes project context as tiered markdown with a machine-readable manifest so agents navigate without burning tokens, while a [Reddit guide to Karpathy's LLM wiki pattern](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) describes having the model itself compile and maintain structured markdown files at scale, skipping RAG entirely.

Packaging and distribution have matured around MCP. [Anthropic's MCPB guide](/reading/2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb) describes bundling a local MCP server into a single-click .mcpb file for Claude Desktop, covering manifest format and runtime bundling. [Databricks' ai-dev-kit](/reading/2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit) takes a composable approach: an MCP server, markdown skills, a Python core library, and a builder app targeting multiple coding assistants. [Mintlify](/reading/2026-04/2026-04-30t231435-mintlify) extends documentation into this space, adding llms.txt and MCP support so knowledge is served to both humans and agents.

Two cross-cutting concerns shape decisions across all of the above. Safety: [Claude Code in Docker](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box) makes the case that agentic coding tools should run sandboxed to prevent credential leaks and accidental production damage, an argument that generalizes to any tool given write access. Cost: [the AI pricing analysis](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on) documents a 75x gap between cheapest and most expensive frontier models, making provider-agnostic architecture the rational default. [gvzdv/claudish-to-english](/reading/2026-08/2026-08-10t220951-gvzdvclaudish-to-english), a Claude Code plugin that rewrites assistant output via a local model, sits at the intersection of both: it uses local inference to post-process cloud model output, treating the two tiers as complementary rather than competing.
