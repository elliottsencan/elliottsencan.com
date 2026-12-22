---
title: Software architecture
summary: >-
  Software architecture governs how systems are structured, how components
  relate, and how those decisions propagate through reliability,
  maintainability, and team cognition — a theme running across UI layout
  strategies, distributed workflows, agent systems, and module design.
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
compiled_at: '2026-12-22T00:18:35.097Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 12683
    output_tokens: 1455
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
  cost_usd: 0.059874
---
Architecture is the set of structural decisions that determine what a system can do, how it fails, and how much it costs to change. Those decisions show up at every level, from how a UI responds to its container to how a distributed workflow survives a process crash.

At the component level, the pressure is toward encapsulation and cohesion. [Kobi Hari's argument against bloated Angular components](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to) is that dozens of inputs signal a failure to decompose responsibility; the Composite Components pattern moves concerns into directives and sub-components so each piece has a clean, narrow API. [Henrique Teixeira's reading of the Single Responsibility Principle](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle) pushes back on the common "do one thing" misreading, arguing that SRP means cohesive grouping under a single accountable responsibility, not maximally fine-grained splitting. [The case for vertical codebase organization](/reading/2026-07/2026-07-04t141323-the-vertical-codebase) extends this to file structure: colocating code by domain rather than technical layer improves both human discoverability and AI-agent effectiveness.

Module boundaries matter for the same reason. [Go Monk's post on deep modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) argues that small interfaces hiding large implementations reduce the cognitive surface area that any reader, human or LLM, must hold in mind. Shallow modules invert this ratio, multiplying the number of things a caller must understand without reducing underlying complexity.

At the distributed systems level, state management is the central concern. [Temporal's durable execution model](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step, letting long-running processes recover from failures automatically. [Jack Vanlightly's taxonomy of durable function forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps this space into stateless functions, sessions, and actors along a behavior-state continuum, showing how platforms like Temporal, Restate, and DBOS each occupy different positions. [Depot's CI orchestrator](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) applies the same thinking concretely: a two-layer Lambda hierarchy with callback-driven coordination eliminates the long-lived process without sacrificing stateful checkpointing.

Agent systems surface the same architectural tensions. [The 12-factor agents project](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) argues for unifying execution state and business state into a single context-window-derived thread rather than maintaining separate tracking systems, citing simplicity, serializability, and recoverability. [Aiyan's data engineering agent case study](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) illustrates why architecture beats prompting: moving through rigid state machine, orchestrator, and single-agent designs, it found that environmental constraints, specifically tool design and context visibility, produced more reliable behavior than prompt adjustments. [Brian Suh's argument](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) is structurally identical: deterministic control flow encoded in software outperforms prompt chains when complexity grows.

Enforcing architectural decisions at the boundary of the codebase is a recurring theme. [MarkdownLM's approach](/reading/2026-04/2026-04-30t231412-form-model-design-angular-signal-forms) centralizes rules into a living knowledge base that blocks non-compliant code at the Git layer. [The piece on banning manual DB commits](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters) uses AST analysis and flake8 plugins to enforce strict layer ownership, treating the constraint as an architectural invariant rather than a convention. [Trunk's merge queue post](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) shows the cost of an architectural choice made the other way: building temp branches off the wrong base commit caused silent data loss because the system had no structural guard.

Documentation and legibility close the loop. [Architecture diagrams carry their own failure modes](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams): unlabeled resources, overloaded master diagrams, and fan traps obscure the structure they are meant to represent. [The AI-native startup playbook](/reading/2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup) makes legibility foundational for a different reason: without written specs and architectural constraints, each AI coding session re-derives decisions from scratch and the codebase drifts toward incoherence. [Auditing a legacy Rails codebase](/reading/2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week) starts with stakeholder interviews rather than tooling because architectural knowledge is often tacit and unevenly distributed long before it appears in any diagram.

Across these sources, the consistent finding is that good architecture reduces the number of things any participant, human or automated, needs to hold in mind at once, and that structural enforcement beats cultural convention when stakes are high enough to matter.
