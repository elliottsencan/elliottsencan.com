---
title: LLM orchestration
summary: >-
  LLM orchestration is the layer of control flow, harness design, and agent
  coordination that determines how language models receive tasks, call tools,
  manage state, and hand off work, with the field rapidly splitting between
  custom-built pipelines and platform-managed loops.
sources:
  - 2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat
  - >-
    2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - 2026-04/2026-04-30t231239-ibrahim-3dorchestrator-supaconductor
  - >-
    2026-05/2026-05-01t104137-harness-design-for-long-running-application-development
  - >-
    2026-05/2026-05-03t110011-getting-up-to-speed-on-multi-agent-systems-part-1-the
  - >-
    2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1
  - >-
    2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate
  - 2026-05/2026-05-03t173528-lthoanggopenagentd
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - 2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors
  - 2026-05/2026-05-18t222802-raellioctowiz
  - 2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents
  - 2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - 2026-06/2026-06-14t094245-agentswarms
  - 2026-06/2026-06-21t112220-agentic-engineering
  - 2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router
  - >-
    2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences
  - 2026-06/2026-06-23t161552-the-coming-loop
  - 2026-06/2026-06-25t195020-strands-agents
  - 2026-07/2026-07-02t052125-jangles-bytepythia
  - 2026-08/2026-08-11t004752-danielmiesslerlifeos
compiled_at: '2026-12-01T08:31:20.527Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6000
    output_tokens: 1302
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
  cost_usd: 0.03753
---
Orchestration sits between a user's intent and the model's output: it schedules tasks, routes requests, maintains state across turns, and decides when to loop, branch, or escalate. As LLM-based systems have grown more capable, the orchestration layer has attracted enormous engineering attention, and the sources here trace a clear arc from early proof-of-concept coordination to production-grade harness design.

The first wave of multi-agent research, surveyed by Christopher Meiklejohn [across the 2023 canonical papers](/reading/2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1), established that agents could coordinate at all, via role assignment, shared workspaces, and structured dialogue. CAMEL, ChatDev, MetaGPT, and AutoGen each encoded different coordination mechanisms, but shared failure modes: no concurrency control, no escalation paths, and brittle loops that collapsed under real workloads. A later survey of debate, shared-notebook state, and the CALM theorem [argues](/reading/2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate) that coordination structure must match task structure, and that distributed systems theory offers formalisms the field has largely ignored.

The reliability problem drove a shift toward deterministic control flow. Brian Suh [makes the case directly](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts): complex tasks need explicit state transitions and validation checkpoints encoded in software, not prompt chains. A data engineering case study [illustrates this empirically](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it), showing that environmental constraints, specifically tool design, ID keys, and context visibility, outperform prompt engineering across three successive architectures.

Anthropus engineering has published several harness designs that address the same problem structurally. The Managed Agents architecture [separates the agent harness, session log, and sandbox into stable interfaces](/reading/2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands) so the system can swap models without breaking clients. A GAN-inspired planner/generator/evaluator architecture [overcomes context anxiety and self-evaluation bias](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) for multi-hour coding sessions. A two-agent initializer-plus-incremental-coder pattern [maintains progress across many context windows](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) by externalizing state to a progress file and git repo. Claude Code's dynamic workflows [push this further](/reading/2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code), letting Claude write its own orchestration scripts that spin up hundreds of parallel subagents for tasks like codebase-wide migrations.

One camp argues against building custom orchestration at all. Aiyan [contends](/reading/2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat) that teams should ship MCP tool servers and agent skills that extend frontier agents like Claude Code rather than maintain their own loops, since the orchestration layer is not a durable competitive advantage. Armin Ronacher [counters implicitly](/reading/2026-06/2026-06-23t161552-the-coming-loop) that harness loops are becoming unavoidable, but warns they amplify LLMs' worst tendencies and risk creating codebases that require machine participation to maintain.

Below the agent layer, routing is its own orchestration problem. DigitalOcean's Inference Router [uses a 30B mixture-of-experts model to match each request to the best-fit model](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) for cost, latency, or quality. Arch-Router [achieves similar alignment with a 1.5B model](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) by mapping queries to user-defined domains without retraining when new models arrive. The enterprise governance layer, sometimes called the AI control plane, [adds identity, policy enforcement, and observability](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) across all agents and tool calls.

Recursive Language Models [address a different orchestration failure mode](/reading/2026-06/2026-06-04t194033-the-potential-of-rlms): context rot. By keeping data in a REPL environment and letting the model pull selectively into token space, the traces produced can be mined to design lower-latency, optimized agents, closing the loop between orchestration design and model behavior.
