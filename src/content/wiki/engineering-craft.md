---
title: Engineering craft
summary: >-
  Engineering craft is the set of practical judgments, tacit knowledge, and
  design sensibilities that determine whether code is durable and clear —
  distinct from raw technical skill, and increasingly relevant as AI tools
  commoditize code production.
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
compiled_at: '2026-12-22T00:11:15.071Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 10087
    output_tokens: 1552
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
  cost_usd: 0.053541
---
Engineering craft is the difference between code that works and code that holds. It encompasses design judgment, naming discipline, module boundaries, and an understanding of what a system actually needs to do versus what seemed convenient to build. Several sources converge on a central tension: as AI tools lower the cost of producing code, craft becomes more important, not less, because the cost of owning bad code has not changed.

The clearest statement of this comes from [Yusuf Aytas](/reading/2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter), who argues that LLMs can generate polished, well-formatted technical debt faster than any individual engineer ever could. Taste and judgment remain the scarce input. [Paolo Galeone](/reading/2026-08/2026-08-05t072544-use-your-brain-engineering-standards-in-the-age-of-llms) calls this the "custodian" trap: engineers who ship AI-generated code they cannot explain have surrendered cognitive ownership, turning a tool into a crutch. [Anton Zaides](/reading/2026-08/2026-08-31t131721-the-i-dont-know-claude-wrote-this-pandemic) documents the same pattern organizationally, noting that teams are drawing a line between delegating to AI and blindly accepting its output. [Abednego Gomes](/reading/2026-05/2026-05-14t223612-the-perils-of-ai-to-the-software-engineering-profession) goes further, arguing that shipping unreviewed AI-generated code in safety-critical systems is not just poor craft but categorically reckless.

Craft operates at every scale of a codebase. At the module level, [Go Monk](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) makes the case for deep modules: small interfaces hiding large implementations reduce cognitive load for humans and LLMs alike. [Kobi Hari](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to) applies a parallel principle to Angular components, showing how bloated input lists signal that a component has outgrown a single coherent concern. [Henrique Teixeira](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle) corrects a frequent misreading of SRP: the principle is about cohesive accountability, not minimal line count, and over-granularizing classes violates the cognitive clarity SRP was meant to enforce. [Dominik](/reading/2026-07/2026-07-04t141323-the-vertical-codebase) extends this to filesystem organization, arguing that colocation by domain rather than technical layer improves cohesion and discoverability.

At the implementation level, craft shows up in small decisions that compound. [Matt Smith](/reading/2026-07/2026-07-16t043206-i-stopped-destructuring-everything) argues that reflexive destructuring optimizes for writing code over reading it, losing the contextual signal carried by an intact object reference. [Arthur Pastel](/reading/2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs) demonstrates how replacing float arithmetic with integer accumulators and reciprocal multiplication in a Rust blur function produced a 5.9x speedup — the kind of gain that requires understanding the operation, not just measuring the output. [Marc Brooker](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) makes a related point about defaults: Nagle's algorithm is obsolete on modern datacenter hardware, but it still silently kills latency because engineers inherit assumptions they never examined.

Craft also lives in what gets built in the first place. [Jim Nielsen](/reading/2026-05/2026-05-05t091632-building-websites-with-llms) argues that replacing JavaScript-powered in-page interactions with separate linked HTML pages is simpler to build and maintain than layered progressive enhancement. [Dan Q](/reading/2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you) reverse-engineered a travel app that was delivering plain HTML over HTTP and replaced it with a lightweight webpage, illustrating how app culture can impose unnecessary costs when the problem did not warrant the abstraction.

Much of engineering craft is tacit. [cekrem](/reading/2026-05/2026-05-19t110710-the-tacit-dimension-why-your-best-engineers-cant-tell-you) draws on Polanyi's philosophy to argue that the most valuable expertise, pattern recognition and design intuition, is structurally inaccessible to AI tools and can only be transmitted through apprenticeship. [Tuhin Nair](/reading/2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise) names the communication version of the same problem: senior engineers frame their knowledge as complexity management while the business thinks in terms of uncertainty reduction, and bridging that gap is itself a craft skill. [Fagner Brack](/reading/2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work) makes the corollary point about hiring: algorithmic interview performance tests a narrow trainable skill, while real engineering requires reading tradeoffs, shipping incrementally, and handling messy unbounded inputs.

The craft dimension of safety is raised by [Daniel Stenberg](/reading/2026-05/2026-05-02t094735-approaching-zero-bugs), who finds no measurable sign that powerful AI-assisted static analysis tools have moved the needle on latent bugs in curl. [Yaron Minsky](/reading/2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming) takes a different view, arguing that agentic coding has made formal verification newly cost-effective precisely because tests alone cannot provide the guarantees that safety demands. Neither position says craft is obsolete; both say the bar for rigor is higher than it has been.
