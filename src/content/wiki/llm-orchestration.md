---
title: LLM orchestration
summary: >-
  LLM orchestration covers the layers, patterns, and tradeoffs involved in
  directing one or more language models through multi-step tasks, from harness
  design and control flow to routing, state management, and multi-agent
  coordination.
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
compiled_at: '2026-12-22T00:15:00.834Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6000
    output_tokens: 1325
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
  cost_usd: 0.037875
---
LLM orchestration refers to the machinery that sits between a raw model call and a completed task: the loops, harnesses, routers, state stores, and coordination protocols that turn a sequence of model invocations into coherent work. The field has matured quickly, and the sources here collectively push back against a single dominant mistake: treating orchestration as primarily a prompting problem.

[Agents Need Control Flow, Not More Prompts](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) makes the case most directly. Reliable agents require deterministic state transitions and validation checkpoints encoded in software, not prompt chains that collapse under complexity. This matches the trajectory described in [Don't Prompt Your Agent for Reliability — Engineer It](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it), where a data engineering agent cycled through a rigid state machine, then an orchestrator, then a single general-purpose agent, with the lesson being that environmental constraints, tool design, and context visibility outperform prompt engineering at every stage.

Harness design is where these principles get implemented. Anthropic's [Harness Design for Long-Running Application Development](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) describes a GAN-inspired planner/generator/evaluator structure that overcomes context anxiety and self-evaluation bias. [Effective Harnesses for Long-Running Agents](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) details a two-agent setup where an initializer scaffolds a feature list and progress file before a coding agent picks up incremental work across multiple context windows. The [harness-forge](/reading/2026-06/2026-06-14t091145-001tmfharness-forge) project operationalizes this further with a propose-score-Pareto loop that optimizes scaffolding rather than model weights. [Recursive Language Models](/reading/2026-06/2026-06-04t194033-the-potential-of-rlms) add another dimension: keeping data in a REPL environment and selectively pulling it into token space reduces context rot, and the resulting execution traces can inform leaner agent designs.

Anthropics [Managed Agents](/reading/2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands) architecture separates the agent harness, session log, and sandbox into stable, swappable interfaces so the system can evolve with models. [Dynamic Workflows in Claude Code](/reading/2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code) extends this outward, letting Claude itself write orchestration scripts that spin up hundreds of parallel subagents for large-scale tasks.

At the multi-agent coordination layer, Christopher Meiklejohn's survey series traces the field from 2023 proof-of-concept systems like CAMEL and AutoGen [Wave 1](/reading/2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1) through debate, shared-notebook state, and the CALM theorem Part 5, arguing that coordination structure must match task structure and that distributed systems theory offers underused formalisms. [The Orchestrator Isn't Your Moat](/reading/2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat) flips this into product strategy: the loop itself is not defensible; invest instead in MCP tool servers and domain-specific APIs that extend frontier agents.

Routing is a related but distinct orchestration concern. DigitalOcean's [Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) uses a 30B mixture-of-experts model to match requests to models by cost, latency, or quality. [Arch-Router](/reading/2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences) achieves comparable alignment with a 1.5B model by mapping queries to user-defined domains without retraining when new models are added. The [AI Control Plane](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) layer sits above routing, handling identity, policy enforcement, and observability across the full agent fleet.

Armin Ronacher offers the sharpest caution in [The Coming Loop](/reading/2026-06/2026-06-23t161552-the-coming-loop): harness loops amplify LLMs' worst tendencies toward defensive, opaque code, and risk producing codebases that require machine participation to maintain. Orchestration solves real scaling problems, but the question of human oversight within those loops remains open.
