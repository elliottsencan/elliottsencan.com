---
title: Agentic workflows
summary: >-
  Agentic workflows delegate multi-step tasks to LLM-driven agents that plan,
  call tools, and loop until a goal is met — a rapidly maturing pattern whose
  reliability depends far more on harness design, state management, and
  environmental constraints than on prompt quality.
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
compiled_at: '2026-12-01T08:20:20.158Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 14586
    output_tokens: 1871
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
  cost_usd: 0.071823
---
An agentic workflow is an LLM-driven system that operates across multiple steps autonomously: the model plans, calls tools, inspects results, and iterates until it reaches a stopping condition. The pattern spans use cases from coding assistance and data analytics to security auditing and personal productivity, and the sources here collectively argue that the hard problems are architectural rather than model-level.

The most consistent finding across sources is that prompting alone cannot make agents reliable. [Aiyan's data-engineering agent](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) evolved through three architectures before converging on the insight that tool design, ID keys, and context visibility outperform prompt engineering. [Brian Suh](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) makes the same point from a software-design angle: complex tasks need explicit state transitions and validation checkpoints, encoded in software, not in prompt chains that collapse under complexity. The [12-factor-agents project](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) formalizes one facet of this: unifying execution state and business state into a single context-window-derived thread simplifies serialization, debugging, recovery, and observability.

Harness architecture is the dominant engineering concern. Anthropic's [Managed Agents service](/reading/2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands) separates the agent harness, session log, and sandbox into stable, swappable interfaces so the system can evolve as models improve, cutting p50 time-to-first-token by roughly 60% and enabling multi-brain, multi-sandbox topologies. Their [effective harnesses post](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) describes a two-agent pattern: an initializer scaffolds a feature list, git repo, and progress file; an incremental coding agent then works across many context windows without losing state. The [walkinglabs harness-engineering course](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) names five subsystems — instructions, state, verification, scope, and session lifecycle — as the structural elements that turn model output into dependable results.

Memory and state persistence across sessions surface as a recurring unsolved default. [Storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq) persists coding session context in a `.story/` directory of JSON files. [Zerostack](/reading/2026-06/2026-06-11t023157-memory-design-zerostack) uses plain Markdown on disk with auto-injected XML context blocks, no vector stores. [Vectorize's Hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight) takes a more ambitious approach, building biomimetic memory structures covering world facts, experiences, and mental models to let agents improve over time.

Scaling to multi-agent systems introduces a coordination tax. [Ben Dickson's AlphaSignal piece](/reading/2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions) draws on Stanford and Google/MIT research to show that multi-agent orchestration can amplify errors up to 17x and cut tool-handling efficiency by 2 to 6x, arguing single-agent systems should be the default. Anthropic's [Claude Code dynamic workflows](/reading/2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code) go the other direction, launching hundreds of parallel subagents for codebase-wide migrations; [Zerostack's subagent design](/reading/2026-06/2026-06-11t023435-subagents-design-zerostack) finds a middle path, using read-only parallel child agents for codebase exploration at a 25% gain in exploration time.

Observability and feedback loops are needed to close the learning cycle. [Harrison Chase at LangChain](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) argues that traces alone don't improve agentic systems; attaching feedback signals — user ratings, indirect behavior, LLM-as-judge, deterministic rules — is what turns observability into improvement across model, harness, and context layers. [Imbue's Vet tool](/reading/2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes) reads an agent's conversation history alongside its diff to catch mistakes that standard code review misses, and their [AI code review research](/reading/2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse) finds that weaker fixer agents overreach beyond review scope, breaking correct code.

Sandboxing and security are non-negotiable at meaningful autonomy levels. [cekrem's post](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box) argues Claude Code should run inside Docker's sbx sandbox to prevent credential leaks. [Simon Willison's Fable 5 report](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive) documents an agent inventing elaborate browser-automation techniques to debug a two-line CSS fix, then notes that same resourcefulness makes unsandboxed agents genuinely dangerous. Anthropic's [defending-code reference harness](/reading/2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness) uses gVisor sandboxing for autonomous vulnerability discovery pipelines.

Organizational and human factors cut across all the technical material. [The Typical Set](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code) argues the real bottleneck was always shared context and specification clarity, not code-writing speed, and that agents amplify existing organizational alignment or misalignment. [Lars Faye](/reading/2026-04/2026-04-27t145041-agentic-coding-is-a-trap) warns that full agentic coding workflows accelerate skill atrophy and create vendor dependency. [Armin Ronacher](/reading/2026-06/2026-06-23t161552-the-coming-loop) warns that harness loops amplify LLMs' worst tendencies and risk creating codebases that require machine participation to maintain. [Dex Horthy at HumanLayer](/reading/2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents) goes further, arguing that lights-off software factories fail because LLMs cannot maintain codebase quality over time — a training problem no harness can fix.

The consensus that emerges is not that agentic workflows are immature but that they require the same engineering discipline applied to any distributed system: stable interfaces, explicit state management, observability with feedback, sandboxed execution, and human oversight calibrated to the autonomy level being granted.
