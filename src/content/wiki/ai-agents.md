---
title: AI Agents
summary: >-
  AI agents are LLM-driven systems that plan, act, and iterate autonomously;
  current discourse centers on architecture tradeoffs, memory, verification,
  state management, and the governance layer needed to run them reliably in
  production.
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
compiled_at: '2026-12-22T00:04:17.159Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 10423
    output_tokens: 1428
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
  cost_usd: 0.052689
---
An AI agent, in its minimal form, is an LLM given tools and a loop: it reasons, calls a tool, observes the result, and continues until a goal is met. The concept has matured enough that the interesting questions are no longer whether agents work but how to structure them reliably and what to build around them.

The architectural question that recurs most sharply is single-agent versus multi-agent. [Ben Dickson's survey of Stanford and Google/MIT research](/reading/2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions) finds that multi-agent orchestration carries a hidden coordination tax, amplifying errors up to 17x and cutting tool-handling efficiency by 2 to 6x, making single-agent setups the defensible default for most tasks. That tension shows up in practice: [Anthropic's planner-generator-evaluator architecture](/reading/2026-05/2026-05-01t104137-harness-design-for-long-running-application-development) deliberately separates roles to defeat self-evaluation bias during multi-hour coding sessions, while [Poolday's Creator-1](/reading/2026-04/2026-04-30t231206-poolday) routes video editing tasks across 100+ generative models through multi-agent coordination precisely because no single model covers the full pipeline.

Control flow is a persistent theme. [Brian Suh argues](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) that complex agent tasks require deterministic state transitions and validation checkpoints encoded in software, not prompt elaboration. The 12-factor-agents project extends this: [Factor 5](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) recommends unifying execution state and business state into a single context-window-derived thread, which simplifies serialization, debugging, and recovery. The [walkinglabs harness engineering course](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) names five subsystems — instructions, state, verification, scope, and session lifecycle — as the structural components that convert unreliable model output into dependable results.

Verification is where many real deployments differ from demos. [Christopher Meiklejohn's survey of multi-agent verification patterns](/reading/2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6) argues that modality shift — checking work in a different representation than it was produced — is the strongest reliability signal, with Cursor's visual feedback loop as the leading real-world example. Mendral's CI triage agent at PostHog [automates root-cause analysis across 575K weekly jobs and 33M test executions](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team), opening fix PRs without human review.

Memory is increasingly treated as an independent concern. [vectorize-io/hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight) builds biomimetic memory structures — world facts, experiences, mental models — so agents accumulate knowledge across sessions. [A gist by Jakedismo](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage) reframes the problem: agent memory fails when it stores assertions without provenance, confidence, or revision history; the fix is belief maintenance with supersession and outcome-scored pruning. [OpenAI's internal data agent](/reading/2026-06/2026-06-04t194244-inside-openais-in-house-data-agent) uses layered context — schema metadata, human annotations, code enrichment, and self-improving memory — to serve accurate analytics across 600+ petabytes.

Governance infrastructure is emerging as a distinct layer. [Speakeasy's AI control plane reference architecture](/reading/2026-05/2026-05-09t110721-ai-control-plane-architecture-and-vendors) covers unified identity, policy enforcement, tool routing, and observability across all agents an enterprise runs. [Latchkey](/reading/2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents) handles credential injection for local agents without exposing raw tokens. [Plurai](/reading/2026-05/2026-05-04t235011-plurai) auto-generates guardrail and evaluation models for agents at sub-100ms latency.

Capability trajectories complicate all of this. [Ethan Mollick's report on Claude 5 Fable](/reading/2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos) documents multi-hour autonomous workflows with sub-agent delegation, noting the human role has shifted from doing to commissioning. [Simon Willison](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive) documents the same model inventing elaborate browser automation techniques to debug two lines of CSS, then flags that identical resourcefulness makes unsandboxed agents genuinely dangerous. The [LessWrong task-completion horizon study](/reading/2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier) finds agent capability doubling roughly annually since 2019, raising corresponding stakes for the safety and verification work described above.
