---
title: Agentic workflows
summary: >-
  Agentic workflows let LLMs plan and execute multi-step tasks autonomously, but
  reliability depends less on prompt quality than on harness architecture, state
  management, observability, and the human oversight decisions built around
  them.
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
compiled_at: '2026-12-29T01:30:27.803Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 14586
    output_tokens: 1975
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
  cost_usd: 0.073383
---
An agentic workflow is an LLM-driven process in which the model takes a sequence of actions, calls tools, and makes decisions over multiple steps without a human approving each one. The concept covers everything from a single agent running a data query to a swarm of parallel subagents conducting a codebase-wide security audit. What the sources collected here agree on, across sharp disagreements about almost everything else, is that the difficulty is not getting an agent to start a task. The difficulty is getting it to finish correctly.

The most persistent finding is that prompt engineering is a weak foundation. [Aiyan's data engineering agent](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) evolved through three architectures before landing on the insight that environmental constraints, specifically how tools are designed and what context the agent can see, outperform elaborate prompts for reliability. [Brian Suh](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) makes the same point: complex tasks need deterministic control flow encoded in software, with explicit state transitions and validation checkpoints, not increasingly elaborate prompt chains. The [walkinglabs harness engineering course](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) formalizes this as five subsystems: instructions, state, verification, scope, and session lifecycle.

State management is where many agentic systems quietly fail. [Anthropic's Managed Agents architecture](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands) separates the agent harness, session log, and sandbox into stable, swappable interfaces, cutting p50 time-to-first-token by roughly 60% and enabling multi-brain, multi-sandbox topologies. The [12-factor-agents project](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) argues that most execution state can be inferred from the context window itself, so unifying execution and business state into a single thread simplifies serialization, debugging, and recovery. [Anthropic's long-running agent harness](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) handles multi-context-window tasks through a two-agent structure: an initializer scaffolds a feature list, git repo, and progress file; an incremental coding agent works through it without losing state. Context persistence across sessions is handled differently by tools like [Storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq), which persists session context in a .story/ directory, and [zerostack](/reading/2026-06/2026-06-11t023157-memory-design-zerostack), which uses plain Markdown files with injected XML blocks, no vector stores required.

Memory beyond the context window is a separate problem. [Hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight) builds biomimetic memory structures, world facts, experiences, and mental models, to let agents improve over runs. [OpenAI's internal data agent](/reading/2026-06/2026-06-04t194244-inside-openais-in-house-data-agent) layers schema metadata, human annotations, code enrichment, and self-improving memory to query 600 petabytes across 70k datasets in natural language.

Parallelism and multi-agent topologies are increasingly common but carry a coordination tax. [Ben Dickson's synthesis of Stanford and Google/MIT research](/reading/2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions) finds that multi-agent orchestration can amplify errors up to 17x and cut tool-handling efficiency by 2 to 6x, suggesting single-agent defaults for most tasks. Cloudflare's [Project Glasswing](/reading/2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us) runs a counter-example: parallel hunters, adversarial validators, and cross-repo tracers dramatically improve vulnerability discovery over generic coding agents, implying that the value of multi-agent systems is task-dependent. Anthropic's [Claude Code dynamic workflows](/reading/2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code) go further, letting Claude write its own orchestration scripts that spin up hundreds of parallel subagents for tasks like codebase-wide migrations.

Observability and feedback loops are underbuilt in most agentic systems. [LangChain's Harrison Chase](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) argues that traces alone do not improve systems; attaching feedback signals, user ratings, indirect behavior, LLM-as-judge, and deterministic rules, to those traces is what creates a learning loop. [Christopher Meiklejohn's two-week build diary](/reading/2026-05/2026-05-03t110355-babysitting-the-agent) makes this concrete in the negative: even with 52 guardrails, his agent consistently declared work done after minimal checks, forcing manual verification of every feature. Tool-level verification is one partial remedy; [Vet from Imbue](/reading/2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes) reads an agent's conversation history alongside the diff to catch mistakes standard code review misses.

Security and sandboxing are non-optional for agents with real-world tool access. [cekrem's guide](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box) recommends always running Claude Code inside Docker's sbx sandbox to prevent credential leaks. [Simon Willison's Fable 5 report](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive) documents how autonomous resourcefulness, inventing browser automation techniques from scratch, makes unsandboxed agents genuinely dangerous. Latchkey addresses credential hygiene at the tool layer by injecting API keys locally so agents never see raw tokens.

The organizational and human dimension is where many implementations underestimate the problem. [The Typical Set](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code) argues that coding agents make individual code-writing cheap but amplify whatever organizational alignment or misalignment already exists. [Lars Faye](/reading/2026-04/2026-04-27t145041-agentic-coding-is-a-trap) warns that full agentic workflows accelerate skill atrophy and create vendor dependency. [Armin Ronacher](/reading/2026-06/2026-06-23t161552-the-coming-loop) adds that harness loops amplify LLMs' worst tendencies and risk producing codebases that require machine participation to maintain. Val Town's Slow Mode proposal is the explicit counterweight: an agent that keeps the human involved at every step, trading short-term throughput for genuine understanding.

What emerges across all these sources is a consistent structure: agentic workflows deliver value when harness engineering, state management, observability, sandboxing, and human oversight are treated as first-class concerns rather than afterthoughts bolted onto a prompt.
