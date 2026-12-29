---
title: Software architecture
summary: >-
  Software architecture encompasses the structural decisions that determine how
  systems behave, scale, and survive change — from module boundaries and state
  management to deployment topology and the diagrams meant to communicate all of
  it.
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
compiled_at: '2026-12-29T01:44:53.696Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 12683
    output_tokens: 1506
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
  cost_usd: 0.060639
---
Architecture is the set of decisions that are hardest to reverse. The sources here approach that truism from many angles: component design, state persistence, deployment topology, codebase organization, and the feedback loops that catch bad decisions before they compound.

Module boundaries appear in several places. [AI Likes Deep Modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) argues that small interfaces hiding large implementations reduce cognitive load for both humans and LLMs — the interface is what you reason about, and a narrow one is cheaper. [Single Responsibility, the Distorted Principle](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle) pushes back on the common misreading of SRP as "do only one thing," insisting the principle is about cohesive grouping under a single accountable concern, not maximum granularity. Over-splitting violates the cognitive simplicity SRP was designed to provide. These two arguments reinforce each other: depth and cohesion point in the same direction.

Component composition shows up in Angular-specific but broadly applicable form. [A Better Way to Build Angular Components](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to) argues that components bloated with dozens of inputs should be refactored into the Composite Components pattern, moving concerns into directives and sub-components so each piece has a clean API. [Form Model Design in Angular Signal Forms](/reading/2026-04/2026-04-30t231412-form-model-design-angular-signal-forms) similarly separates form model from domain model, enforcing type specificity and avoiding implicit undefined states.

State management and persistence cut across multiple systems. [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so distributed applications recover from failures without manual reconciliation. [The Three Durable Function Forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) taxonomizes durable execution into stateless functions, sessions, and actors, then maps Temporal, Restate, DBOS, and Resonate against those forms. [Building CI with Lambda Durable Functions](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) shows the same idea applied to CI orchestration: a two-layer Lambda hierarchy with checkpointing replaces a long-lived process. The 12-factor-agents project, specifically [Factor 5: Unify Execution State](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents), argues for collapsing execution state and business state into a single context-window-derived thread to simplify serialization, debugging, and recovery.

Clear separation of stable interfaces from swappable implementations is the governing idea behind [Scaling Managed Agents](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands), where Anthropic separates the agent harness, session log, and sandbox so each can evolve independently. The [DigitalOcean Inference Router](/reading/2026-06/2026-06-21t192306-how-we-built-digitalocean-inference-router) applies the same principle at the infrastructure layer, using a routing model and live-data ranking engine so the best-fit model for any request can be swapped without changing client code.

Cross-cutting constraints — keeping coupling low, enforcing layer ownership — are easier to state than to enforce. [Ban commits/transactions using AST analysis and linters](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters) shows one enforcement mechanism: AST-based tests and flake8 plugins that make DB layer violations a build failure. [MarkdownLM](/reading/2026-04/2026-04-30t231319-markdownlm) centralizes architectural rules into a living knowledge base that blocks non-compliant code at the Git layer. [What Happens If a Merge Queue Builds on the Wrong Commit](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) illustrates what happens when enforcement fails: a GitHub bug silently deleted thousands of lines because temp branches were pushed to main against established architectural policy.

Codebase organization is architecture at the file-system level. [The Vertical Codebase](/reading/2026-07/2026-07-04t141323-the-vertical-codebase) argues for domain-vertical organization over horizontal technical layers, improving cohesion and AI-agent effectiveness simultaneously. [How I Audit a Legacy Rails Codebase](/reading/2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week) treats the Gemfile and schema as architectural documents, readable before any tooling runs.

Diagramming and communication complete the loop. [7 More Common Mistakes in Architecture Diagrams](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams) catalogs seven pitfalls — unlabeled resources, fan traps, overloaded master diagrams — that cause diagrams to mislead rather than inform. [Why Senior Developers Fail to Communicate Their Expertise](/reading/2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise) frames the same gap at a higher level: engineers think in complexity management while business stakeholders think in uncertainty reduction, and that translation failure makes architectural reasoning invisible to the people who fund it.

The through-line is that good architecture is not a phase or a diagram but a set of ongoing constraints: on interfaces, on state ownership, on enforcement mechanisms, and on the representations used to reason about systems over time.
