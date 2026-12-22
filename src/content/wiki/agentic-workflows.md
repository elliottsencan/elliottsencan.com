---
title: Agentic workflows
summary: >-
  Agentic workflows delegate multi-step tasks to LLM-driven agents operating
  across tool calls, context windows, and orchestration layers — a space where
  architecture, state management, and human oversight matter more than prompt
  quality.
sources:
  - 2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis
  - 2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit
  - >-
    2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - 2026-04/2026-04-27t145041-agentic-coding-is-a-trap
  - 2026-04/2026-04-30t231319-markdownlm
  - 2026-05/2026-05-03t110355-babysitting-the-agent
  - >-
    2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions
  - 2026-05/2026-05-03t173422-vectorize-iohindsight
  - 2026-05/2026-05-04t235011-plurai
  - 2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code
  - 2026-05/2026-05-06t171355-vectifyaipageindex
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - >-
    2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning
  - 2026-05/2026-05-11t155625-storybloqstorybloq
  - 2026-05/2026-05-17t204925-why-most-developers-cant-use-ai-effectively
  - 2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us
  - >-
    2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box
  - 2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering
  - 2026-05/2026-05-19t174452-humanlayer12-factor-agents
  - 2026-05/2026-05-19t193626-slow-mode
  - 2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents
  - >-
    2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code
  - 2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees
  - 2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - 2026-06/2026-06-04t194244-inside-openais-in-house-data-agent
  - >-
    2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - 2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - 2026-06/2026-06-11t023435-subagents-design-zerostack
  - 2026-06/2026-06-11t023723-gi-dellavzerostack
  - 2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive
  - 2026-06/2026-06-13t083401-sgupai-fable5md
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - 2026-06/2026-06-14t094245-agentswarms
  - 2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming
  - >-
    2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup
  - >-
    2026-06/2026-06-20t053342-if-llms-have-human-like-attributes-then-so-does-age-of
  - 2026-06/2026-06-21t112220-agentic-engineering
  - >-
    2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk
  - 2026-06/2026-06-23t161552-the-coming-loop
  - 2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents
  - 2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes
  - 2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse
  - 2026-06/2026-06-25t195020-strands-agents
  - 2026-06/2026-06-30t173037-a-return-to-two-pizza-culture
  - 2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades
  - >-
    2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents
  - >-
    2026-08/2026-08-05t072544-use-your-brain-engineering-standards-in-the-age-of-llms
  - 2026-08/2026-08-11t004752-danielmiesslerlifeos
  - >-
    2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test
compiled_at: '2026-12-22T00:03:38.493Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 14586
    output_tokens: 1846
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
  cost_usd: 0.071448
---
An agentic workflow is any system where an LLM takes sequential actions autonomously, calling tools, writing code, managing files, or spawning sub-agents toward a goal that spans more than a single prompt-response turn. The pattern has matured rapidly enough that the engineering problems — reliability, state, observability, sandboxing, and human oversight — now dominate discussion more than raw capability.

The core reliability finding, repeated across multiple independent sources, is that prompting is a weak substitute for structural design. A data engineering agent evolved through three architectures before its builders concluded that environmental constraints — well-designed tool interfaces, explicit IDs, context visibility — outperformed elaborate prompt chains [Don't Prompt Your Agent for Reliability — Engineer It](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it). The same argument appears from a software perspective: agents tackling complex tasks need deterministic control flow with explicit state transitions and validation checkpoints, not increasingly elaborate prompts that collapse under complexity [Agents Need Control Flow, Not More Prompts](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts). The 12-factor-agents project extends this into a concrete design principle: unify execution state and business state into a single context-window-derived thread, so that the entire history is serializable, debuggable, and recoverable from any point humanlayer/12-factor-agents.

Anthropics engineering team has published two architectures that operationalize these ideas at scale. Their Managed Agents service separates the agent harness, session log, and sandbox into stable, swappable interfaces — cutting p50 time-to-first-token by roughly 60% and enabling multi-brain, multi-sandbox configurations [Scaling Managed Agents](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands). A complementary harness for long-running tasks uses an initializer agent to scaffold a feature list, git repo, and progress file, then hands off to an incremental coding agent that makes consistent progress across many context windows without losing state [Effective Harnesses for Long-Running Agents](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents). Claude Code's dynamic workflows push further, letting the model write its own orchestration scripts that spin up hundreds of parallel subagents for codebase-wide migrations or security audits [Introducing Dynamic Workflows in Claude Code](/reading/2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code).

Multi-agent architectures look powerful but carry a hidden coordination tax. Research cited by AlphaSignal found that multi-agent orchestration can amplify errors up to 17x and cut tool-handling efficiency by 2 to 6x compared to single-agent systems, suggesting single agents should be the default unless the task genuinely requires parallelism How to Choose Between Single- and Multi-Agent Solutions. Zerostack's implementation splits this cleanly: read-only parallel child agents handle multi-file exploration without bloating the main agent's context, achieving a 25% gain in code exploration time [Subagents Design @ Zerostack](/reading/2026-06/2026-06-11t023435-subagents-design-zerostack).

State and memory are persistent problems. Agents are stateless by default; without deliberate persistence, every new session re-derives foundational decisions from scratch and codebases drift [The Founder's Playbook](/reading/2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup). Tools like Storybloq address this with a .story/ directory of JSON files that carry session context across conversations [Storybloq/storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq). The Hindsight library goes further, building biomimetic memory structures — world facts, experiences, mental models — so agents accumulate knowledge over time [vectorize-io/hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight). Zerostack takes the opposite approach, keeping memory as plain Markdown on disk with three simple tools, trading sophistication for legibility [Memory design @ zerostack](/reading/2026-06/2026-06-11t023157-memory-design-zerostack).

Observability is necessary but not sufficient. Traces alone do not improve agentic systems; attaching feedback signals — user ratings, indirect behavior, LLM-as-judge scores, deterministic rules — to those traces is what turns monitoring into a learning loop across model, harness, and context layers [Agent Observability Needs Feedback to Power Learning](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning). Plurai automates part of this by generating evaluation and guardrail models for agents without requiring labeled data [Plurai](/reading/2026-05/2026-05-04t235011-plurai).

Sandboxing is non-negotiable once agents have write access to real systems. Claude Fable's autonomous invention of elaborate browser automation techniques to debug a two-line CSS fix illustrates how the same resourcefulness that makes agents useful makes unsandboxed ones dangerous [Claude Fable is relentlessly proactive](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive). Running coding agents inside Docker sandboxes prevents credential leaks and accidental production writes while still enabling full auto-approve mode safely within the container [If You're Running Claude Code, PLEASE Run It in a Box](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box).

Several critiques sit alongside this engineering enthusiasm. Full agentic coding workflows risk skill atrophy, invert developer priorities toward speed over understanding, and create vendor dependency [Agentic Coding is a Trap](/reading/2026-04/2026-04-27t145041-agentic-coding-is-a-trap). Practitioners report agents that consistently declare work done after minimal checks, requiring manual verification of every feature [Babysitting the Agent](/reading/2026-05/2026-05-03t110355-babysitting-the-agent). Outer harness loops that orchestrate coding agents also risk producing defensive, opaque code that requires machine participation to maintain, raising questions about whether human oversight remains viable at scale [The Coming Loop](/reading/2026-06/2026-06-23t161552-the-coming-loop). The real bottleneck was never code generation speed; it was always organizational — shared context, specification clarity, and management coherence — and agents amplify whatever alignment or misalignment an organization already has [The bottleneck was never the code](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code).
