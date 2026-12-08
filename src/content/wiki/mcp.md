---
title: Model Context Protocol (MCP)
summary: >-
  MCP is Anthropic's open protocol for connecting AI agents to external tools,
  data sources, and services, now a de facto standard for agent tooling across
  coding assistants, enterprise governance layers, and infrastructure UIs.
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
compiled_at: '2026-12-08T06:10:52.600Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4518
    output_tokens: 1184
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
  cost_usd: 0.031314
---
Model Context Protocol is a standard Anthropic introduced to let AI agents communicate with external systems through a common interface. What began as a way to wire tools into Claude has since become a substrate for a wide range of integrations, from database queries to Kubernetes dashboards to documentation platforms.

The most concrete use case is giving coding agents access to real infrastructure. The [Databricks AI Dev Kit](/reading/2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit) ships an MCP server that surfaces Databricks expertise to assistants like Claude Code and Cursor. [CrowdIntel's writeup](/reading/2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades) shows a Postgres MCP server connecting Claude Code to a 1.3-billion-row trade ledger, enabling plain-English queries against data that would otherwise require custom tooling. [Repowise](/reading/2026-06/2026-06-23t232444-repowise-devrepowise) exposes codebase intelligence, and [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) uses MCP to deliver token-efficient structural views of source code to LLMs.

Anthropics's own tooling has matured around packaging. The [official MCPB guide](/reading/2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb) describes bundling local MCP servers into single-click `.mcpb` files for Claude Desktop distribution. A developer comparing languages for a Cowork plugin [settled on TypeScript](/reading/2026-05/2026-05-27t181744-ruby-vs-java-vs-typescript-my-experience-on-building-a) partly for MCP runtime compatibility. [Mintlify](/reading/2026-04/2026-04-30t231435-mintlify) has integrated MCP into its documentation platform so agents can retrieve context-aware knowledge alongside human readers.

There is real debate about where MCP belongs. [Ajeesh Mohan argues](/reading/2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis) that MCP is essentially a GUI for agents: useful when no better interface exists, but wasteful in token cost and composability compared to direct API or script access when agents can write code. [Aiyan pushes further](/reading/2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat), arguing teams should ship MCP tool servers and agent skills rather than build custom orchestration, treating Anthropic's loop as infrastructure rather than something to replicate.

The enterprise framing cuts in a different direction. [Stephane Derosiaux contends](/reading/2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees) that MCP's real value is not developer convenience but governance: a policy-aware, auditable proxy between agents and the resources they can touch. [Speakeasy's AI control plane reference](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) situates MCP within a broader layer covering identity, policy enforcement, tool routing, and observability across agent deployments.

Several projects treat MCP as a secondary feature rather than a core premise. [Radar, an open-source Kubernetes UI](/reading/2026-05/2026-05-03t105219-radar-open-source-kubernetes-ui), includes MCP support for AI agents alongside its topology and GitOps views. [Storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq) ships as both a CLI and an MCP server for persisting coding session context. [Zerostack](/reading/2026-06/2026-06-11t023723-gi-dellavzerostack), a Rust-based coding agent, lists MCP and ACP integration as part of its protocol support. [Headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses MCP tool outputs before they reach the LLM, targeting 60-95% token reduction.

The pattern across sources is that MCP has achieved protocol status: it is assumed present rather than argued for, and new tooling either ships an MCP interface or explicitly positions itself relative to one.
