---
title: LLM tooling
summary: >-
  The ecosystem of tools built around LLMs for local inference, context
  management, knowledge organization, MCP integration, and cost-aware
  deployment, covering everything from sandboxed coding assistants to
  token-compression proxies.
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
compiled_at: '2026-12-01T08:31:43.523Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4372
    output_tokens: 1056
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
  cost_usd: 0.028956
---
LLM tooling spans a wide surface area: local inference runtimes, context-shaping utilities, knowledge base frameworks, MCP servers, and pricing-aware deployment strategies. What unites these otherwise disparate tools is a shared concern with making language models useful, safe, and economically viable in practice.

On the local inference side, [oobabooga/textgen](/reading/2026-05/2026-05-05t071908-oobaboogatextgen) provides a fully offline desktop environment with an OpenAI-compatible API, GGUF support, tool-calling, and MCP integration. [Helply](/reading/2026-05/2026-05-14t222554-piyush-mishra-00helply) takes a similar backend-agnostic approach for meeting transcription, letting users choose between cloud providers and local runtimes like Ollama or LM Studio. [Friends Don't Let Friends Use Ollama](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama) adds a critical note here: Ollama's abstraction over llama.cpp comes with performance trade-offs, opaque naming, and a cloud pivot that may not suit users who need local-first reliability.

Context engineering is a recurring theme. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) applies wavelet transforms to source code to produce multi-resolution structural views, giving LLMs precise context without language-specific parsers. [Headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs and RAG chunks before they reach the model, cutting token usage by 60-95%. [LostWarrior/knowledge-base](/reading/2026-04/2026-04-30t232126-lostwarriorknowledge-base) organizes project context as tiered markdown with a machine-readable manifest so agents can navigate without burning excess tokens. The Reddit thread on [Karpathy's LLM wiki pattern](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) describes a complementary approach: having the model itself build and maintain structured Markdown knowledge bases, querying them at scale without RAG.

MCP has become a connective layer across much of this tooling. [Databricks ai-dev-kit](/reading/2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit) ships Databricks expertise to coding assistants via an MCP server alongside markdown skills and a Python core library. [Mintlify](/reading/2026-04/2026-04-30t231435-mintlify) surfaces documentation to both human readers and LLMs through MCP and llms.txt support. Anthropic's [MCPB guide](/reading/2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb) standardizes local MCP server distribution as single-click .mcpb bundles for Claude Desktop.

Safety and cost round out the picture. [Running Claude Code inside Docker](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box) prevents credential leaks and accidental production changes while still allowing auto-approve mode. On pricing, a [Superframeworks analysis](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on) notes that a 75x spread between the cheapest and most expensive frontier models makes provider-agnostic architecture essential from day one. Finally, claudish-to-english illustrates the long tail of LLM tooling: a simple Claude Code plugin that pipes assistant output through a local model to rewrite verbose responses into plain language.
