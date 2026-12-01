---
title: Software architecture
summary: >-
  Software architecture encompasses the structural decisions that determine how
  systems are organized, how components communicate, and how complexity is
  managed — choices that shape reliability, maintainability, and the ability to
  evolve.
sources:
  - 2026-04/2026-04-24t085352-building-a-ui-without-breakpoints
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - >-
    2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with
  - 2026-04/2026-04-30t231319-markdownlm
  - 2026-04/2026-04-30t231412-form-model-design-angular-signal-forms
  - 2026-04/2026-04-30t231511-temporal
  - >-
    2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to
  - 2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways
  - >-
    2026-05/2026-05-01t104137-harness-design-for-long-running-application-development
  - 2026-05/2026-05-01t112302-the-three-durable-function-forms
  - 2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6
  - >-
    2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit
  - 2026-05/2026-05-04t231343-ai-likes-deep-modules
  - 2026-05/2026-05-06t204115-platform-engineering-end-to-end
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - 2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla
  - >-
    2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise
  - 2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us
  - 2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions
  - 2026-05/2026-05-19t174452-humanlayer12-factor-agents
  - >-
    2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - >-
    2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for
  - 2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - 2026-06/2026-06-11t023435-subagents-design-zerostack
  - >-
    2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store
  - 2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams
  - >-
    2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage
  - 2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown
  - 2026-06/2026-06-13t081411-signals-the-push-pull-based-algorithm
  - >-
    2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup
  - >-
    2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week
  - 2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router
  - 2026-06/2026-06-23t232444-repowise-devrepowise
  - 2026-07/2026-07-04t141323-the-vertical-codebase
  - 2026-07/2026-07-05t170602-building-a-cloud
  - >-
    2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters
  - >-
    2026-07/2026-07-16t080520-the-descent-what-happened-to-the-frontend-while-you-werent
  - 2026-08/2026-08-29t224355-how-llms-actually-work
compiled_at: '2026-12-01T08:35:03.292Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 12683
    output_tokens: 1348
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
  cost_usd: 0.058269
---
Architecture is not a phase of development that ends before coding begins. It is the continuous accumulation of structural decisions: how modules are bounded, how state flows, how interfaces are drawn, and where enforcement lives. The sources collected here range from frontend layout systems to distributed workflow engines to AI agent harnesses, but a consistent theme runs through them: the place where a constraint lives determines how well it holds.

The modularity literature is blunt on this. [AI Likes Deep Modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) argues that small interfaces hiding large implementations reduce complexity for both humans and LLMs, contrasting this with shallow modules that expose implementation detail and force callers to absorb cognitive load. The [Single Responsibility Principle](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle) piece reinforces this: SRP is about cohesive grouping under a single accountable responsibility, not about atomizing classes until they do nothing. Over-granularizing is itself an architectural failure. Kobi Hari makes the same point for Angular: components bloated with dozens of inputs should be refactored using the Composite Components pattern, [moving concerns into directives and sub-components](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to) so each boundary remains coherent. The [vertical codebase](/reading/2026-07/2026-07-04t141323-the-vertical-codebase) argument extends this to file organization: collocating code by domain vertical rather than technical layer keeps related behavior together, improving cohesion and making codebases more legible to both developers and AI agents.

Where enforcement lives matters enormously. [MarkdownLM's Lun tool](/reading/2026-04/2026-04-30t231412-form-model-design-angular-signal-forms) blocks non-compliant code at the Git layer before it merges, centralizing architectural rules into a living knowledge base that agents query in real time. [Banning manual DB commits via AST linters](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters) applies the same principle to database layer ownership. Zod schema validation in Angular [catches unexpected backend shapes at dev time](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) rather than at runtime. The pattern is the same: push enforcement as close to authorship as possible.

State management is where many architectures quietly fail. The 12-factor-agents project argues that [execution state and business state should be unified](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) into a single context-window-derived thread, making the system trivially serializable and recoverable. Temporal's durable execution model [persists workflow state at every step](/reading/2026-04/2026-04-30t231511-temporal), and Jack Vanlightly's taxonomy maps this across three durable function forms — stateless functions, sessions, and actors — showing how [Temporal, Restate, DBOS, and Resonate each implement these patterns](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms). Depot CI's orchestrator demonstrates a practical instantiation: [AWS Lambda durable functions run a stateful CI scheduler](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) without keeping a long-lived process alive, using a two-layer hierarchy and callback-driven coordination.

Agent architectures surface the same structural tensions at a higher level. The data engineering agent in [Don't Prompt Your Agent for Reliability](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) evolved through three architectures before settling on environmental constraints over prompt engineering. Anthropic's Managed Agents service [decouples the harness, session log, and sandbox](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands) into stable interfaces precisely so implementations can be swapped as models improve. Brian Suh's argument that [agents need deterministic control flow encoded in software](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) rather than elaborate prompts is an architectural claim, not a prompt-engineering one.

Diagramming and documentation close the loop. [Seven common mistakes in architecture diagrams](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams) include unlabeled resources, overloaded master diagrams, and oversimplified behavioral flows — failures of communication that propagate into misunderstood systems. The [AI-native startup playbook](/reading/2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup) makes the documentation argument concrete: without architectural decisions written down somewhere the AI can read, each session re-derives foundational decisions from scratch and the codebase drifts. Architecture that cannot be communicated is architecture that will not survive the next collaborator, human or model.
