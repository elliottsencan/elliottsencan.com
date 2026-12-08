---
title: AI agents
summary: >-
  Autonomous AI agents that perceive, plan, and act across multi-step tasks are
  maturing rapidly, but the engineering challenges around state management,
  verification, memory, coordination overhead, and safety remain unsolved and
  consequential.
sources:
  - 2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat
  - 2026-04/2026-04-29t171532-vision-language-models-better-faster-stronger
  - 2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team
  - 2026-04/2026-04-30t231206-poolday
  - 2026-04/2026-04-30t231239-ibrahim-3dorchestrator-supaconductor
  - 2026-04/2026-04-30t232126-lostwarriorknowledge-base
  - 2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways
  - >-
    2026-05/2026-05-01t104137-harness-design-for-long-running-application-development
  - >-
    2026-05/2026-05-03t103643-sycophantic-chatbots-cause-delusional-spiraling-even-in
  - 2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6
  - >-
    2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions
  - 2026-05/2026-05-03t173422-vectorize-iohindsight
  - 2026-05/2026-05-03t173528-lthoanggopenagentd
  - 2026-05/2026-05-04t235011-plurai
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - 2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors
  - 2026-05/2026-05-14t222554-piyush-mishra-00helply
  - 2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering
  - 2026-05/2026-05-18t222802-raellioctowiz
  - >-
    2026-05/2026-05-19t134831-finite-attention-why-burnout-isnt-your-fault-and-how
  - 2026-05/2026-05-19t174452-humanlayer12-factor-agents
  - 2026-05/2026-05-28t074225-welcome-robot-overlords-please-dont-fire-us
  - 2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness
  - 2026-06/2026-06-04t194244-inside-openais-in-house-data-agent
  - 2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison
  - 2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos
  - >-
    2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier
  - 2026-06/2026-06-11t023056-what-we-built-in-2-weeks-zerostack
  - >-
    2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage
  - 2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive
  - 2026-06/2026-06-13t083401-sgupai-fable5md
  - 2026-06/2026-06-21t112220-agentic-engineering
  - 2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents
  - 2026-06/2026-06-25t195020-strands-agents
  - 2026-07/2026-07-02t052125-jangles-bytepythia
  - 2026-07/2026-07-09t161342-ai-2040-plan-a
  - 2026-08/2026-08-11t004752-danielmiesslerlifeos
  - >-
    2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test
compiled_at: '2026-12-08T05:59:58.763Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 10423
    output_tokens: 1371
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
  cost_usd: 0.051834
---
An AI agent is a system in which a language model drives a loop of perception, reasoning, and action, often across many steps, without a human directing each one. The concept has moved from research curiosity to production infrastructure fast enough that the engineering discipline around it is still catching up to the deployment pace.

The most basic design question is whether a task needs one agent or many. [Ben Dickson's survey of Stanford and Google/MIT research](/reading/2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions) finds that multi-agent orchestration carries a hidden coordination tax: errors can compound up to 17x and tool-handling efficiency drops 2 to 6x compared to single-agent baselines. The default should be a single agent unless the workload is genuinely parallel or the complexity clearly justifies the overhead. Where multi-agent systems do apply, verification becomes critical. [Christopher Meiklejohn's survey of verification patterns](/reading/2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6) argues the key variable is modality shift: checking work in a different representation than it was produced in catches errors that self-review misses.

State management is another persistent design problem. [The 12-factor-agents project](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) argues that execution state and business state should be unified into a single context-window-derived thread rather than tracked in separate systems, simplifying serialization, debugging, and recovery. [Brian Suh](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) makes a complementary point: elaborate prompt chains collapse under complexity, and reliable agents need deterministic control flow with explicit state transitions encoded in software. The [walkinglabs harness engineering course](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) formalizes this into five subsystems: instructions, state, verification, scope, and session lifecycle.

Memory is a related but distinct problem. [Vectorize's Hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight) builds biomimetic memory structures to let agents improve over time. A more fundamental critique comes from [Jakedismo's belief-maintenance piece](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage): current systems store assertions without provenance, confidence scores, or revision history, so stale or contradicted facts persist. [OpenAI's internal data agent](/reading/2026-06/2026-06-04t194244-inside-openais-in-house-data-agent) addresses this in practice with layered context including schema metadata, human annotations, and self-improving memory, achieving reliable natural-language queries across 600+ petabytes.

For long-running work, Anthropic's own engineers describe a GAN-inspired planner/generator/evaluator architecture to overcome self-evaluation bias during multi-hour autonomous coding sessions [in their harness design post](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development). Real-world deployment confirms the ambition: [Ethan Mollick's report on Claude Fable](/reading/2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos) documents multi-hour agentic workflows that delegate to sub-agents and produce complex software autonomously, while [Mendral's CI agent](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team) handles 575K weekly CI jobs by tracing flaky tests to root causes and opening fix PRs without human direction.

Agents need governance infrastructure to operate safely at scale. The [AI control plane overview from Speakeasy](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) describes the enterprise layer needed to unify identity, policy enforcement, tool routing, and observability across agent deployments. [Simon Willison's Claude Fable writeup](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive) makes the safety case concrete: an agent that invents elaborate browser automation to debug a two-line CSS fix is impressive and dangerous for the same reason. [Sandboxing and agentic vulnerability pipelines](/reading/2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness) illustrate one response, while [sgup's operating instructions](/reading/2026-06/2026-06-13t083401-sgupai-fable5md) address the softer discipline of epistemic hygiene and rollback during long coding sessions.

Strategically, [Aiyan argues](/reading/2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat) that teams building on top of frontier agents should skip custom orchestration and invest instead in MCP tool servers and domain-specific skills, letting Anthropic or similar providers maintain the agent loop. The moat is the domain context and APIs, not the orchestration layer itself.
