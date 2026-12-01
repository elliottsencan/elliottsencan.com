---
title: Model Context Protocol (MCP)
summary: >-
  MCP is Anthropic's open protocol for connecting AI agents to external tools
  and data sources, now adopted widely as infrastructure for agentic workflows,
  enterprise governance, and developer tooling.
sources:
  - 2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis
  - 2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat
  - 2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit
  - 2026-04/2026-04-30t231435-mintlify
  - 2026-05/2026-05-03t105219-radar-open-source-kubernetes-ui
  - 2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors
  - 2026-05/2026-05-11t155625-storybloqstorybloq
  - 2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb
  - >-
    2026-05/2026-05-27t181744-ruby-vs-java-vs-typescript-my-experience-on-building-a
  - 2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees
  - >-
    2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for
  - 2026-06/2026-06-11t023723-gi-dellavzerostack
  - 2026-06/2026-06-20t145835-chopratejasheadroom
  - 2026-06/2026-06-23t232444-repowise-devrepowise
  - 2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades
  - 2026-08/2026-08-10t220951-gvzdvclaudish-to-english
aliases:
  - model-context-protocol
compiled_at: '2026-12-01T08:32:09.894Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4518
    output_tokens: 1079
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
  cost_usd: 0.029739
---
The Model Context Protocol is a standard that lets AI agents call external tools, query databases, and consume structured context through a common interface. At its simplest, an MCP server exposes capabilities that an agent can invoke at runtime, without the agent needing bespoke integration code for each system it touches.

The most common use is attaching domain knowledge or data access to coding agents. [Databricks AI Dev Kit](/reading/2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit) ships an MCP server alongside markdown skills and a Python library so that agents like Claude Code or Cursor can query Databricks infrastructure in context. [Repowise](/reading/2026-06/2026-06-23t232444-repowise-devrepowise) exposes codebase health scores and architectural analysis the same way. [CrowdIntel](/reading/2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades) used a Postgres MCP server to let Claude Code query 1.3 billion Polymarket trade rows in plain English. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) is an MCP server that transforms source code into multi-resolution structural signals, cutting token costs without sacrificing context quality.

On the distribution side, Anthropic now supports packaging local MCP servers as `.mcpb` bundles for one-click installation in Claude Desktop, with a Connectors Directory for discovery [as documented in their official guide](/reading/2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb). A developer comparing Ruby, Java, and TypeScript for a Claude plugin [ultimately chose TypeScript](/reading/2026-05/2026-05-27t181744-ruby-vs-java-vs-typescript-my-experience-on-building-a) specifically for MCP runtime compatibility.

The protocol's enterprise case rests on governance. [Derosiaux argues](/reading/2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees) that MCP's real value is not developer convenience but the ability to place a policy-aware, auditable proxy between agents and the resources they can touch. [Speakeasy's AI control plane reference](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) frames MCP as one piece of a broader governance layer covering identity, routing, and observability across agent fleets.

Not everyone agrees MCP is the right primitive for every use case. [Mohan at Mad About Code](/reading/2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis) argues MCP is effectively a GUI for AI agents: useful when the agent cannot write code, but wasteful for capable agents that should call APIs or scripts directly. [Aiyan](/reading/2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat) takes a different angle, arguing teams should build MCP tool servers rather than custom orchestration frameworks and let frontier agents handle the loop.

Beyond coding assistants, MCP is appearing as a surface in adjacent tools. [Radar](/reading/2026-05/2026-05-03t105219-radar-open-source-kubernetes-ui) exposes Kubernetes topology through MCP so agents can query cluster state. [Mintlify](/reading/2026-04/2026-04-30t231435-mintlify) serves documentation to both humans and LLMs via MCP. [Storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq) wraps session context persistence as an MCP server so agents retain state across coding sessions. [Headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) sits as an MCP proxy that compresses tool outputs before they reach the model, cutting token usage by 60 to 95 percent.
