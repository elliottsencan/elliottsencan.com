---
title: LLM orchestration
summary: >-
  LLM orchestration covers the architectures, harnesses, and control structures
  that coordinate one or more language models through multi-step tasks, and a
  growing body of practice suggests the hard problems are structural, not
  prompting problems.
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
compiled_at: '2026-12-29T01:41:20.932Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6000
    output_tokens: 1166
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
  cost_usd: 0.03549
---
Orchestration in LLM systems refers to the layer that decides what a model does next, routes its outputs, manages state across turns, and coordinates multiple models or agents toward a shared goal. The term encompasses everything from a simple loop that feeds tool results back into a context window to multi-agent pipelines with planners, generators, evaluators, and routing layers.

The earliest multi-agent research, surveyed by Christopher Meiklejohn, treated coordination as the primary research question. Papers like CAMEL, ChatDev, MetaGPT, and AutoGen each proposed different coordination mechanisms, but [Meiklejohn's Wave 1 retrospective](/reading/2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1) identifies shared failure modes: no concurrency control, no escalation paths, no durable state. Those gaps became the design problems practitioners have been solving since.

Anthropics engineering posts represent the most detailed public record of how production orchestration matures. Their Managed Agents service [explicitly separates](/reading/2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands) the agent harness, session log, and execution sandbox into swappable interfaces so the system can evolve as models improve. A separate post on [harness design for long-running apps](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) describes a GAN-inspired planner/generator/evaluator triad that runs multi-hour coding sessions without accumulating context rot. The practical upshot from both: the harness is not scaffolding you remove when the model gets smarter; it is a durable engineering surface.

That view is contested. Aiyan argues that [the orchestrator is not your moat](/reading/2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat) and that teams should skip custom orchestration frameworks entirely, shipping MCP tool servers and agent skills that extend frontier agents like Claude Code instead. The same author's post on [engineering agent reliability](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) concedes that environmental constraints, tool design, and context visibility outperform prompt engineering, but concludes a single general-purpose agent often beats elaborate state machines once the environment is correctly structured.

Brian Suh's piece on [control flow](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) is blunter: reliable agents need deterministic state transitions and validation checkpoints encoded in software, not prompt chains. Anthropic's own [effective harnesses post](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) operationalizes this with a two-agent initializer/incremental-coder split that maintains progress across context windows via a written file, not model memory.

Routing is a distinct orchestration sub-problem. DigitalOcean's [Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B mixture-of-experts model to match each request to the best-fit model for cost, latency, or quality. The [Arch-Router paper](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) takes a lighter approach, using a 1.5B model aligned to user-defined domains and action types that generalizes to new models without retraining.

At the governance layer, Speakeasy's [AI control plane reference](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) frames orchestration as an enterprise policy problem: identity, tool routing, and observability need unification across every agent and system in a fleet. This sits above individual harness design and closer to infrastructure.

Armin Ronacher raises the most uncomfortable question. [The Coming Loop](/reading/2026-06/2026-06-23t161552-the-coming-loop) acknowledges that harness loops are becoming unavoidable but warns they amplify LLM tendencies toward defensive, opaque code and risk producing codebases that require machine participation to maintain. The orchestration layer, in that reading, is not neutral infrastructure; it shapes what kind of software gets built and who can understand it.
