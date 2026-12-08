---
title: LLM tooling
summary: >-
  The ecosystem of servers, SDKs, local runtimes, documentation platforms, and
  context-management libraries built to extend what language models can do in
  real development workflows.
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
compiled_at: '2026-12-08T06:10:23.155Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4372
    output_tokens: 1064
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
  cost_usd: 0.029076
---
LLM tooling spans the layer between a raw model API and a working product: servers that expose capabilities to agents, local runtimes for private inference, libraries that manage context budgets, and platforms that keep documentation machine-readable.

MCP has become a connective tissue across much of this layer. The Databricks AI Dev Kit packages domain expertise as an MCP server consumed by Claude Code, Cursor, and Gemini CLI [databricks-solutions/ai-dev-kit](/reading/2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit). Anthropic ships a `.mcpb` bundle format so local MCP servers can be distributed to Claude Desktop as single-click installs [Build a Desktop Extension with MCPB](/reading/2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb). WaveScope takes the pattern further by applying wavelet transforms to source code and serving multi-resolution structural views through MCP, giving models precise context without language-specific parsers [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for).

Context efficiency is a recurring pressure. Headroom compresses tool outputs, logs, and RAG chunks before they reach the model, cutting token usage by 60-95% [chopratejas/headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom). The Karpathy-inspired wiki pattern sidesteps RAG entirely by having the model compile and maintain structured Markdown that it can query directly [How to Implement Karpathy's LLM Knowledge Base](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base). LostWarrior's knowledge-base CLI structures project context into tiered files with a machine-readable manifest so agents can navigate without burning excess tokens [LostWarrior/knowledge-base](/reading/2026-04/2026-04-30t232126-lostwarriorknowledge-base).

Local inference tooling has its own tensions. oobabooga/textgen provides a fully offline web UI with an OpenAI-compatible API, GGUF support, tool-calling, and MCP server integration [oobabooga/textgen](/reading/2026-05/2026-05-05t071908-oobaboogatextgen). Ollama is the dominant entry point for local models, but a pointed critique argues it obscures its llama.cpp dependency, ships inferior inference performance, and is pivoting toward closed-source cloud products [Friends Don't Let Friends Use Ollama](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama). The claudish-to-english plugin routes Claude Code output through a local Ollama instance for plain-language rewriting, illustrating how local and cloud runtimes get combined in the same workflow [gvzdv/claudish-to-english](/reading/2026-08/2026-08-10t220951-gvzdvclaudish-to-english).

On the documentation side, Mintlify positions itself as AI-native by supporting llms.txt and MCP so that the same content serves human readers and model context windows [Mintlify](/reading/2026-04/2026-04-30t231435-mintlify). Security concerns surface when tooling gains real execution power: running Claude Code inside a Docker sandbox prevents credential leaks and accidental production damage while still allowing auto-approve mode [If You're Running Claude Code, PLEASE Run It in a Box](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box). The 75x spread in model pricing across providers reinforces a design principle common to most of these tools: build provider-agnostic from the start so cost structure stays flexible [The AI Model Pricing War](/reading/2026-05/2026-05-31t072101-the-ai-model-pricing-war-is-here-and-your-margins-depend-on).
