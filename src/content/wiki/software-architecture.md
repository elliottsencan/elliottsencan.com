---
title: Software architecture
summary: >-
  Software architecture encompasses structural decisions about how systems are
  organized, how components communicate, and how constraints propagate — choices
  that determine whether a codebase stays legible and evolvable as it scales.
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
compiled_at: '2026-12-08T06:13:30.095Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 12683
    output_tokens: 1529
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
  cost_usd: 0.060984
---
Architecture is the set of decisions that shape what a system can become. Individual component choices accumulate into structural patterns that either contain complexity or amplify it, and the sources here illuminate that tension across domains: UI layout, agent systems, distributed workflows, frontend organization, and cloud infrastructure.

In frontend work, the dominant architectural question is whether layout belongs to the viewport or to the component. [Building a UI Without Breakpoints](/reading/2026-04/2026-04-24t085352-building-a-ui-without-breakpoints) argues that viewport-centric breakpoints create a brittle coupling between component and container; replacing them with container queries and fluid `clamp()` values moves layout responsibility to where it belongs — the component boundary. That principle echoes at a larger scale in how frontend codebases should be organized: [The Vertical Codebase](/reading/2026-07/2026-07-16t080520-the-descent-what-happened-to-the-frontend-while-you-werent) and [The Vertical Codebase](/reading/2026-07/2026-07-04t141323-the-vertical-codebase) argue for grouping code by domain vertical rather than horizontal technical layers, because colocation by feature keeps related concerns together and reduces long-range coupling.

Module design choices carry similar weight. [AI Likes Deep Modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) makes the case that small interfaces hiding large implementations reduce the cognitive surface area that any reader — human or LLM — needs to hold in mind. [Single Responsibility, the Distorted Principle](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle) complements this by correcting the common misreading of SRP: the principle is about cohesive accountability, not minimal line count, and over-granularizing classes defeats the simplicity SRP exists to provide.

Data layer ownership is another structural fault line. [Ban commits/transactions using AST analysis and linters](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters) argues that manual DB commits scattered through application code create implicit coupling that only surfaces at runtime; banning them via AST linters encodes the ownership rule at the tooling layer rather than relying on convention.

For distributed and long-running systems, the architecture question is how state and execution relate. Temporal's durable execution model ([Temporal](/reading/2026-04/2026-04-30t231511-temporal)) persists workflow state at every step, eliminating manual reconciliation. [The Three Durable Function Forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) taxonomizes this into stateless functions, sessions, and actors along a behavior-state continuum — a framework that maps cleanly onto [Building CI with Lambda durable functions](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions), which uses a two-layer Lambda hierarchy to run a checkpointed CI scheduler without keeping a persistent process alive.

Agent system architecture has its own recurring lessons. The evolution from rigid state machine to orchestrator to single general-purpose agent in [Don't Prompt Your Agent for Reliability — Engineer It](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) shows that environmental constraints — tool design, ID keys, context visibility — do more for reliability than prompts. [Agents Need Control Flow, Not More Prompts](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts) reaches the same conclusion from first principles: deterministic control flow encoded in software outperforms elaborate prompt chains. The 12-factor approach [humanlayer/12-factor-agents](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) adds that unifying execution state and business state into a single context-window thread simplifies serialization, debugging, and recovery.

Anthropics's managed agents work ([Scaling Managed Agents](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands)) generalizes this further: separating the harness, session log, and sandbox into stable interfaces lets implementations be swapped as models improve — the same interface-stability principle that [AI Likes Deep Modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) recommends for modules.

Architecture decisions also propagate through tooling and documentation. [MarkdownLM](/reading/2026-04/2026-04-30t231319-markdownlm) centralizes architectural rules into a knowledge base AI agents query at runtime, blocking non-compliant code at the Git layer. The AI-native startup playbook [The Founder's Playbook](/reading/2026-06/2026-06-17t130655-the-founders-playbook-building-an-ai-native-startup) makes this concrete: without specs and architectural decisions written down in a form AI can read, each coding session re-derives foundational choices from scratch, and the codebase drifts toward incoherence.

[7 More Common Mistakes in Architecture Diagrams](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams) surfaces a documentation-side failure mode: diagrams that overload a single view, omit labels, or oversimplify behavioral flows mislead rather than communicate — the diagram is itself an architectural artifact that can go wrong.

Underlying all of this is what [Why Senior Developers Fail to Communicate Their Expertise](/reading/2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise) names directly: architecture is fundamentally about managing complexity, but the people making architectural decisions often fail to translate that frame into the uncertainty-reduction language that stakeholders understand. The gap between those two vocabularies is as much a structural problem as any dependency cycle.
