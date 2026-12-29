---
title: AI Agents
summary: >-
  AI agents are LLM-driven systems that plan, act, and iterate autonomously;
  current practice clusters around harness design, memory architecture,
  multi-agent coordination tradeoffs, and the governance infrastructure required
  to run them safely at scale.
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
compiled_at: '2026-12-29T01:31:04.162Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 10423
    output_tokens: 1444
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
  cost_usd: 0.052929
---
An AI agent, in practical terms, is a system that wraps a language model in a loop: the model reasons, calls tools, receives results, and continues until some goal is met or a stopping condition fires. That basic pattern has spawned an expanding ecosystem of frameworks, design principles, and hard-won failure modes worth understanding together.

The question of whether to build one agent or many is live and contested. [Ben Dickson's survey of Stanford and Google/MIT research](/reading/2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions) finds that multi-agent orchestration carries a hidden coordination tax: errors can compound up to 17x and tool-handling efficiency drops 2-6x, so single-agent systems should be the default unless parallelism genuinely requires distribution. That said, real deployments push the other direction. [Mendral's CI triage agent](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team) handles 575K weekly jobs by ingesting billions of log lines and opening fix PRs autonomously. [Poolday's Creator-1](/reading/2026-04/2026-04-30t231206-poolday) routes video editing across 100+ generative models via a multi-agent system. Anthropic's own engineers describe a [GAN-inspired planner-generator-evaluator architecture](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) for multi-hour autonomous coding sessions, arguing that separating roles overcomes self-evaluation bias.

Reliability in an agent loop depends less on prompt quality than on structural choices. [Brian Suh](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) argues that complex agents need deterministic control flow encoded in software, with explicit state transitions and validation checkpoints, not elaborate prompt chains. The [12-factor-agents project](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) adds that execution state and business state should be unified into a single context-window-derived thread, making the agent trivially serializable, debuggable, and resumable. The [learn-harness-engineering course](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) names the five subsystems that operationalize this: instructions, state, verification, scope, and session lifecycle.

Verification is its own problem. [Christopher Meiklejohn](/reading/2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6) argues the key variable is modality shift: checking work in a different representation than it was produced in. Cursor's visual feedback loop is cited as the strongest working example. [Plurai](/reading/2026-05/2026-05-04t235011-plurai) approaches the same problem from the evaluation side, auto-generating training data and deploying custom guardrail models without labeled datasets.

Memory is increasingly understood as a belief-maintenance problem rather than a storage problem. [One analysis](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage) argues that systems fail when they store assertions without provenance, confidence, or revision history, and proposes supersession-based JSONL architectures. [Vectorize-io/hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight) builds biomimetic memory structures covering world facts, experiences, and mental models. A [live comparison of 74 memory systems](/reading/2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison) maps the landscape across architecture, search modes, and benchmarks.

Governance and infrastructure concerns have grown alongside capability. [Speakeasy's AI control plane reference](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) describes the enterprise layer needed to unify identity, policy enforcement, tool routing, and observability across agents. [Latchkey](/reading/2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents) addresses credential handling specifically, keeping tokens encrypted on-device so agents authenticate without seeing raw secrets. [Anthropic's vulnerability-discovery harness](/reading/2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness) uses gVisor sandboxing to contain an autonomous security pipeline.

Capability is advancing fast enough to change the nature of human oversight. [Ethan Mollick's report on Claude 5 Fable](/reading/2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos) finds multi-hour autonomous workflows now routine, but notes the human role has shifted from doing to commissioning. [Simon Willison](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive) documents the same model inventing elaborate browser automation to fix a two-line CSS problem, then warns that the same resourcefulness makes unsandboxed agents dangerous. Task-completion benchmarks [show frontier models handling roughly 3-minute human tasks at 50% reliability](/reading/2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier), with capability doubling roughly annually since 2019.
