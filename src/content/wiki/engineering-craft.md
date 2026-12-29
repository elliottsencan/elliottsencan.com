---
title: Engineering craft
summary: >-
  Engineering craft is the set of habits, judgment calls, and design
  sensibilities that separate code that works from code that holds up — spanning
  system structure, low-level optimization, tooling discipline, and knowing when
  not to build.
sources:
  - 2026-04/2026-04-24t085352-building-a-ui-without-breakpoints
  - 2026-04/2026-04-24t085927-modern-fluid-typography-using-css-clamp
  - >-
    2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work
  - 2026-04/2026-04-30t231027-munificentcraftinginterpreters
  - >-
    2026-04/2026-04-30t231815-shell-tricks-that-actually-make-life-easier-and-save-your
  - >-
    2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to
  - 2026-05/2026-05-02t094735-approaching-zero-bugs
  - 2026-05/2026-05-04t231343-ai-likes-deep-modules
  - 2026-05/2026-05-05t091632-building-websites-with-llms
  - >-
    2026-05/2026-05-08t112608-your-onboarding-is-a-hazing-ritual-and-you-call-it-agile
  - >-
    2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise
  - 2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs
  - >-
    2026-05/2026-05-14t223612-the-perils-of-ai-to-the-software-engineering-profession
  - 2026-05/2026-05-18t113714-yaml-thats-norway-problem
  - >-
    2026-05/2026-05-19t110710-the-tacit-dimension-why-your-best-engineers-cant-tell-you
  - 2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter
  - 2026-05/2026-05-30t210309-90percent-of-the-t-distribution
  - 2026-05/2026-05-31t164252-reviewing-large-changes-with-jujutsu
  - 2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle
  - 2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering
  - >-
    2026-06/2026-06-10t220929-navigating-the-age-old-problem-of-checkmarks-in-ui-with
  - 2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams
  - 2026-06/2026-06-13t081411-signals-the-push-pull-based-algorithm
  - 2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming
  - 2026-06/2026-06-18t024208-the-git-commands-i-run-before-reading-any-code
  - >-
    2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week
  - 2026-06/2026-06-21t231758-nasa-technical-report-20070005136
  - 2026-06/2026-06-22t000701-the-idiot-index-for-code
  - 2026-06/2026-06-22t001042-how-to-leave
  - 2026-06/2026-06-22t170134-if-your-product-is-great-it-doesnt-need-to-be-good
  - 2026-06/2026-06-22t182141-the-systemic-decay-of-tech-hiring
  - >-
    2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests
  - 2026-06/2026-06-30t173037-a-return-to-two-pizza-culture
  - 2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter
  - 2026-07/2026-07-03t044356-project-gutenberg-document-33283
  - 2026-07/2026-07-04t141323-the-vertical-codebase
  - 2026-07/2026-07-07t170607-the-software-engineering-war
  - 2026-07/2026-07-09t070315-the-submarine
  - >-
    2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs
  - >-
    2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you
  - >-
    2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters
  - 2026-07/2026-07-16t043206-i-stopped-destructuring-everything
  - >-
    2026-07/2026-07-16t080520-the-descent-what-happened-to-the-frontend-while-you-werent
  - 2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time
  - 2026-08/2026-08-03t025839-dont-be-a-meat-proxy
  - >-
    2026-08/2026-08-05t072544-use-your-brain-engineering-standards-in-the-age-of-llms
  - >-
    2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude
  - 2026-08/2026-08-31t131721-the-i-dont-know-claude-wrote-this-pandemic
compiled_at: '2026-12-29T01:37:44.214Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 10087
    output_tokens: 1596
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
  cost_usd: 0.054201
---
Engineering craft resists a clean definition because it operates at every scale simultaneously. A 5.9× speedup in a blur function achieved by replacing float arithmetic with integer accumulators and reciprocal multiplication [5× faster fast_blur](/reading/2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs) and a week-one Rails audit that starts with stakeholder interviews before touching any tooling [auditing a legacy Rails codebase](/reading/2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week) are both expressions of the same underlying discipline: choosing the right tool for the problem in front of you, with full awareness of what that choice costs.

At the structural level, craft shows up in how complexity is managed. Deep modules, with small interfaces hiding large implementations, make systems easier for both humans and AI to reason about [AI Likes Deep Modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules). The Single Responsibility Principle, properly understood, is not "do only one thing" but "group behaviors under a single accountable concern" — over-granularizing violates the cognitive simplicity the principle was meant to provide [Single Responsibility](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle). Angular components bloated with dozens of inputs suffer the same failure mode; the Composite Components pattern moves concerns into directives and sub-components so each piece remains encapsulable [Angular Components](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to). And organizing frontend codebases by domain vertical rather than by technical layer improves cohesion and discoverability [The Vertical Codebase](/reading/2026-07/2026-07-04t141323-the-vertical-codebase).

Craft also lives in small, local decisions. Reflexive JavaScript destructuring optimizes for writing rather than reading — keeping the original object reference preserves context that scattered variable names destroy [stopped destructuring](/reading/2026-07/2026-07-16t043206-i-stopped-destructuring-everything). Shell shortcut fluency and script safety flags prevent an entire class of silent failures [Shell Tricks](/reading/2026-04/2026-04-30t231815-shell-tricks-that-actually-make-life-easier-and-save-your). Nagle's algorithm silently kills latency in modern datacenter environments because it was designed for a hardware context that no longer exists [TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time). YAML's Norway problem — where the country code NO parses as false — persists across popular libraries a decade after the spec fixed it, because correct behavior requires knowing where the specification and implementation diverge [YAML Norway](/reading/2026-05/2026-05-18t113714-yaml-thats-norway-problem).

Then there are the judgment calls that do not reduce to rules. Impressive performance gains often fail to change outcomes because attention thresholds, discrete capacity increments, and pipeline backpressure absorb the improvement before it reaches the user [performance gains](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter). Over-engineered code has an idiot index just as inflated manufacturing costs do — the ratio of complexity to actual value delivered [idiot index](/reading/2026-06/2026-06-22t000701-the-idiot-index-for-code). Fluid CSS layouts using container queries and clamp() instead of viewport breakpoints are not just technically cleaner; they reflect a principled understanding of what a component actually needs to know about its context [building UI without breakpoints](/reading/2026-04/2026-04-24t085352-building-a-ui-without-breakpoints).

Algorithm interviews test a narrow, trainable skill that weakly correlates with production performance — real engineering requires reading tradeoffs, shipping incrementally, and handling messy unbounded real-world inputs [algorithms for interviews](/reading/2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work). The most valuable engineering expertise is structurally tacit: pattern recognition, design intuition, and unwritten conventions that cannot be surfaced on demand and can only be transmitted through apprenticeship [tacit dimension](/reading/2026-05/2026-05-19t110710-the-tacit-dimension-why-your-best-engineers-cant-tell-you). Senior developers communicate in terms of complexity management while the rest of the business thinks in uncertainty reduction — bridging that gap is itself a craft skill [senior developers](/reading/2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise).

AI does not dissolve any of this. It lowers the cost of producing code but not the cost of owning it — taste and judgment still determine whether generated code becomes an asset or accelerated technical debt [code quality](/reading/2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter). Shipping AI-generated code without review is reckless and causes skill atrophy [perils of AI](/reading/2026-05/2026-05-14t223612-the-perils-of-ai-to-the-software-engineering-profession). Engineers who let AI write code they do not understand are surrendering cognitive ownership [Claude pandemic](/reading/2026-08/2026-08-31t131721-the-i-dont-know-claude-wrote-this-pandemic). The countervailing argument — that strong CI/CD and engineering discipline can use AI as an amplifier rather than a crutch — does not contradict this; it restates the same underlying commitment to understanding what is being shipped [engineering standards](/reading/2026-08/2026-08-05t072544-use-your-brain-engineering-standards-in-the-age-of-llms). Curl's bug data shows no measurable sign that even powerful AI-assisted static analysis tools are driving open-source projects toward zero latent bugs [approaching zero bugs](/reading/2026-05/2026-05-02t094735-approaching-zero-bugs). The craft remains.
