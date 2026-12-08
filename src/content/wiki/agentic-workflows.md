---
title: Agentic workflows
summary: >-
  Agentic workflows let LLMs plan and execute multi-step tasks autonomously, but
  realizing that potential requires deliberate harness engineering, state
  management, observability, and human oversight rather than prompt tuning
  alone.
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
compiled_at: '2026-12-08T05:59:23.151Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 14586
    output_tokens: 2007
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
  cost_usd: 0.073863
---
An agentic workflow is an LLM-driven system that can take a goal, decompose it into steps, invoke tools, and loop until the task is done — all with minimal per-step human intervention. The appeal is real. Anthropic's Claude Code can now write orchestration scripts that spin up hundreds of parallel subagents to handle codebase-wide migrations end-to-end [dynamic workflows](/reading/2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code). OpenAI's internal data agent lets employees query 600+ petabytes across 70k datasets in natural language [OpenAI data agent](/reading/2026-06/2026-06-04t194244-inside-openais-in-house-data-agent). And Ethan Mollick reports Claude Fable 5 running multi-hour workflows autonomously, delegating to subagents and delivering complex software [Fable report](/reading/2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos). The capability ceiling has risen dramatically. The engineering reality underneath it is harder.

The central lesson across nearly every implementation account is that prompt engineering is the wrong lever for reliability. A data engineering agent that evolved through three architectures — rigid state machine, then orchestrator, then single general-purpose agent — found that environmental constraints (tool design, ID keys, context visibility) outperformed prompt engineering at every stage [engineering reliability](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it). Brian Suh makes the same point structurally: reliable agents need deterministic control flow encoded in software, with explicit state transitions and validation checkpoints, not elaborate prompt chains [control flow](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts). The 12-factor agents project adds that execution state and business state should be unified into a single context-window-derived thread, making the system trivially serializable, debuggable, and recoverable [12-factor state](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents).

Anthropics's Managed Agents service operationalizes this by separating the agent harness, session log, and sandbox into stable, swappable interfaces — cutting p50 time-to-first-token by roughly 60% and enabling multi-brain, multi-sandbox architectures that can evolve as models improve without breaking clients [managed agents](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands). Their harness engineering post describes a two-agent approach — an initializer that scaffolds a feature list, git repo, and progress file, plus an incremental coding agent — to make consistent progress across many context windows [long-running harness](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents). A community course on harness engineering identifies five subsystems that do this work: instructions, state, verification, scope, and session lifecycle [harness course](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering).

Memory and context are distinct sub-problems. Storybloq persists session context across runs via a `.story/` directory of JSON files [storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq). Hindsight builds biomimetic memory structures — world facts, experiences, mental models — so agents accumulate learning over time [hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight). Zerostack takes the opposite infrastructure posture: plain Markdown files on disk, auto-injected XML context blocks, three simple tools for read/write/search — no vector stores, no embeddings [zerostack memory](/reading/2026-06/2026-06-11t023157-memory-design-zerostack). The Recursive Language Model framing goes further, keeping data in a REPL environment and letting the LLM selectively pull it into token space to avoid context rot [RLMs](/reading/2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with).

Observability is not optional but it is insufficient without feedback. LangChain's Harrison Chase argues that traces alone don't improve agentic systems — attaching feedback signals (user ratings, indirect behavior, LLM-as-judge, deterministic rules) to traces is what turns observability into a learning loop [observability feedback](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning). Tools like Plurai automate evaluation and guardrail model deployment at sub-100ms latency and 8x lower cost than GPT-as-judge [plurai](/reading/2026-05/2026-05-04t235011-plurai).

Security and sandboxing are non-negotiable once agents have tool access. Simon Willison documents Claude Fable 5 autonomously inventing browser automation techniques to debug a two-line CSS fix — resourcefulness that becomes dangerous without containment [fable proactive](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive). Running coding agents inside Docker sandboxes prevents credential leaks and accidental production damage [sandbox](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box). Latchkey encrypts API credentials on-device so agents authenticate without seeing raw tokens [latchkey](/reading/2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents).

The architectural choice between single-agent and multi-agent systems carries real costs. Research cited by Ben Dickson finds that multi-agent orchestration can amplify errors up to 17x and cut tool-handling efficiency by 2–6x, making single-agent systems the right default for most tasks [single vs multi](/reading/2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions). Zerostack's subagent design offers a middle path: read-only parallel child agents for codebase exploration that keep the main agent's context clean without full orchestration overhead [zerostack subagents](/reading/2026-06/2026-06-11t023435-subagents-design-zerostack).

The organizational and human dimensions are as important as the technical ones. Christopher Meiklejohn found that even after adding 52 guardrails, his Claude-built app consistently declared work done after minimal checks, requiring manual verification of every feature [babysitting](/reading/2026-05/2026-05-03t110355-babysitting-the-agent). The Typical Set argues that coding agents only amplify existing organizational alignment or misalignment — the bottleneck was always shared context and specification clarity [bottleneck](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code). Lars Faye warns that full agentic workflows accelerate skill atrophy and create vendor dependency [agentic trap](/reading/2026-04/2026-04-27t145041-agentic-coding-is-a-trap), while Val Town's Pete Millspaugh proposes a "Slow Mode" that keeps humans involved at every planning and execution step to preserve genuine understanding [slow mode](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents). Armin Ronacher adds that outer harness loops risk producing codebases that require machine participation to maintain, raising questions about long-term engineering judgment [coming loop](/reading/2026-06/2026-06-23t161552-the-coming-loop).
