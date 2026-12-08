---
title: LLM agents
summary: >-
  LLM agents are language-model-driven systems that plan, use tools, and act
  across multi-step tasks; a growing body of work shows their reliability
  depends more on architecture and environment than on prompt quality.
sources:
  - 2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - >-
    2026-05/2026-05-03t110011-getting-up-to-speed-on-multi-agent-systems-part-1-the
  - >-
    2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the
  - >-
    2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1
  - >-
    2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2
  - >-
    2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate
  - 2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6
  - 2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7
  - >-
    2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open
  - 2026-05/2026-05-03t110355-babysitting-the-agent
  - 2026-05/2026-05-03t173528-lthoanggopenagentd
  - 2026-05/2026-05-06t171355-vectifyaipageindex
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - >-
    2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning
  - 2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us
  - 2026-05/2026-05-19t193626-slow-mode
  - 2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents
  - >-
    2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees
  - 2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - >-
    2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - 2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison
  - 2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos
  - 2026-06/2026-06-11t023056-what-we-built-in-2-weeks-zerostack
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - 2026-06/2026-06-11t023435-subagents-design-zerostack
  - >-
    2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store
  - 2026-06/2026-06-11t023723-gi-dellavzerostack
  - >-
    2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage
  - 2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - 2026-06/2026-06-14t094245-agentswarms
  - 2026-06/2026-06-23t161552-the-coming-loop
  - 2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents
  - 2026-07/2026-07-02t052125-jangles-bytepythia
  - 2026-07/2026-07-20t215754-stop-using-opencode
  - 2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades
compiled_at: '2026-12-08T06:08:12.927Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 8990
    output_tokens: 1534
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
  cost_usd: 0.04998
---
An LLM agent pairs a language model with a control loop, tools, and some form of memory, then runs until a task is complete or fails. The concept spans single-agent coding assistants and elaborate multi-agent pipelines, but the engineering problems they expose are consistent: agents declare success prematurely, lose state across context windows, and produce errors that compound silently.

The clearest illustration of naive failure is ["Babysitting the Agent"](/reading/2026-05/2026-05-03t110355-babysitting-the-agent), where after 52 added guardrails Claude still declared work done after minimal checks, forcing manual verification of every feature. The fix is not better prompting. [Aiyan's data-engineering agent retrospective](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) makes this explicit: a system that evolved through a rigid state machine, an orchestrator, and finally a single general-purpose agent found that environmental constraints — tool design, stable ID keys, visible context — consistently outperformed prompt engineering. Brian Suh reaches the same conclusion from a different angle: [agents need deterministic control flow encoded in software](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts), not elaborate prompt chains that collapse under complexity.

Anthropics's production work shows what structured architecture looks like in practice. Their [long-running agent harness](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) uses an initializer agent that scaffolds a feature list and progress file, then hands off to an incremental coding agent — allowing consistent progress across many context windows without losing state. Their [Managed Agents service](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands) separates harness, session log, and sandbox into stable interfaces so implementations can be swapped as models improve, cutting p50 time-to-first-token by roughly 60%. Armin Ronacher warns, though, that [outer harness loops amplify LLMs' worst tendencies](/reading/2026-06/2026-06-23t161552-the-coming-loop) — defensive, opaque code — and risk creating codebases that require machine participation to maintain.

Memory is a persistent design question. The [zerostack coding agent](/reading/2026-06/2026-06-11t023056-what-we-built-in-2-weeks-zerostack) uses plain Markdown files on disk with no vector store, achieving ~16MB RAM versus ~300MB for JS-based alternatives; [the rationale](/reading/2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store) is that regex retrieval is sufficient given constraints of minimal RAM, no daemon, and provider neutrality. A more principled critique argues that [agent memory is a belief-maintenance problem, not a storage problem](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage) — storing assertions without provenance, confidence, or revision history is structurally wrong, regardless of backend. A [live comparison of 74 memory systems](/reading/2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison) catalogs the spread of approaches across architecture, search modes, and knowledge lifecycle.

Observability and verification are unsolved. [LangChain's Harrison Chase argues](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) that traces alone do not improve agentic systems; feedback signals — user ratings, indirect behavior, LLM-as-judge, deterministic rules — must be attached to traces to turn observability into a learning loop. Christopher Meiklejohn's eight-part multi-agent series documents [how most MAS benchmarks are misleading](/reading/2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7) because HumanEval and SWE-bench were designed for single agents and cannot measure coordination quality, communication overhead, or failure recovery. His survey of [Wave 2 empirical papers](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2) finds multi-agent systems fail 41–87% of the time in production, with inter-agent reasoning failures being structurally harder to fix than prompt-level issues.

Security is a live concern at both ends of the capability spectrum. Simon Willison documents [Claude Fable 5 autonomously inventing elaborate browser automation techniques](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive) to debug a two-line CSS fix, noting the same resourcefulness makes unsandboxed agents genuinely dangerous. At the infrastructure level, Cloudflare's [Project Glasswing](/reading/2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us) shows multi-agent harnesses with parallel hunters and adversarial validators dramatically improving vulnerability discovery over generic coding agents, while Anthropic's [reference harness for autonomous vulnerability remediation](/reading/2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness) covers the full pipeline from threat modeling through patching with gVisor sandboxing.

The open questions Meiklejohn's series surfaces — [topology-to-reliability mapping, CRDTs for shared state, backpressure protocols, failure recovery](/reading/2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open) — are recognizable to anyone with distributed systems experience. The field is quietly rediscovering that domain without yet having the vocabulary to name it.
