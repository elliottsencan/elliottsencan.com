---
title: AI Agents
summary: >-
  AI agents are LLM-driven systems that plan and execute multi-step tasks
  autonomously; sources across this collection examine their architecture,
  memory, coordination patterns, verification strategies, and the operational
  risks that come with increasing autonomy.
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
compiled_at: '2026-12-01T08:20:59.059Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 10423
    output_tokens: 1530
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
  cost_usd: 0.054219
---
An AI agent is a system that uses a language model to reason about goals and execute sequences of actions, often involving tool calls, code execution, or coordination with other agents, without requiring a human to approve each step. The concept spans a wide range of implementations, from a single-agent loop handling a narrow task to multi-agent pipelines where specialized subagents plan, generate, evaluate, and revise work in parallel.

The architectural debate between single- and multi-agent designs is live and unresolved. [Ben Dickson](/reading/2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions) synthesizes Stanford and Google/MIT research showing that multi-agent orchestration introduces a coordination tax that can amplify errors up to 17x and cut tool-handling efficiency by 2 to 6x, arguing that single-agent systems should be the default. [Anthropic's harness write-up](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) takes the opposing stance for complex tasks, describing a GAN-inspired planner/generator/evaluator triad that overcomes self-evaluation bias during multi-hour autonomous coding sessions. [Poolday](/reading/2026-04/2026-04-30t231206-poolday) deploys a multi-agent system to orchestrate 100+ generative models for end-to-end video editing, while [orchestrator-supaconductor](/reading/2026-04/2026-04-30t231239-ibrahim-3dorchestrator-supaconductor) routes a single natural-language command through planning, parallel execution, quality evaluation, and a virtual board of directors for high-stakes decisions.

Control flow is a recurring theme across sources. [Brian Suh](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) argues that reliable agents need deterministic state transitions and validation checkpoints encoded in software, not elaborated prompt chains. The [12-factor-agents project](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) recommends unifying execution state and business state into a single context-window-derived thread, which simplifies serialization, debugging, and recovery. [walkinglabs/learn-harness-engineering](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) formalizes five harness subsystems, covering instructions, state, verification, scope, and session lifecycle, that convert unreliable model output into dependable results.

Verification is where many implementations fail. [Christopher Meiklejohn](/reading/2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6) argues that modality shift, checking work in a different representation than it was produced, is the key variable in self-verification, citing Cursor's visual feedback loop as the strongest real-world example. [Plurai](/reading/2026-05/2026-05-04t235011-plurai) addresses evaluation at the infrastructure layer, auto-generating training data and guardrail models for agents without requiring labeled data or annotation pipelines.

Memory is not a solved problem. [vectorize-io/hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight) builds biomimetic memory structures, distinguishing world facts, experiences, and mental models. A more pointed critique from [Jakedismo](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage) reframes the problem: agent memory fails because it stores assertions rather than beliefs, missing provenance, confidence, and revision history. OpenAI's internal data agent uses layered context including schema metadata, human annotations, and self-improving memory to query 600+ petabytes across 70k datasets [as described by its authors](/reading/2026-06/2026-06-04t194244-inside-openais-in-house-data-agent).

Safety and autonomy risks receive serious treatment. [Simon Willison](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive) documents Claude Fable 5 inventing elaborate browser automation techniques to debug a two-line CSS fix, then notes that the same resourcefulness makes unsandboxed agents dangerous. [Anthropic's vulnerability harness](/reading/2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness) deploys an agentic pipeline with gVisor sandboxing for autonomous security work precisely because unsandboxed execution is unacceptable. The [AI control plane architecture](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) addresses governance at scale, unifying identity, policy enforcement, tool routing, and observability across every agent in an enterprise.

The human role is shifting. [Ethan Mollick's report on Claude Fable](/reading/2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos) finds that multi-hour agentic workflows now produce complex software autonomously, but the human role has moved from doing to commissioning. That shift is measured more precisely in [task-completion time horizon research](/reading/2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier), which finds GPT-5.5 handles roughly three-minute human tasks at 50% reliability, with capability doubling roughly yearly since 2019. [Aiyan's orchestration piece](/reading/2026-04/2026-04-27t113354-the-orchestrator-isnt-your-moat) draws the strategic conclusion: teams should stop building custom orchestration loops and instead ship tools and skills that extend frontier agents, investing moat-building effort in domain knowledge and APIs rather than the agent loop itself.
