---
title: Engineering craft
summary: >-
  Engineering craft is the set of habits, judgment, and tacit knowledge that
  separates production-ready work from code that merely compiles — spanning
  design decisions, tooling discipline, communication, and the wisdom to know
  when simplicity beats cleverness.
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
compiled_at: '2026-12-08T06:06:43.167Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 10087
    output_tokens: 1510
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
  cost_usd: 0.052911
---
Craft in software engineering is not a single skill but a posture: the accumulated practice of making deliberate choices at every scale, from a variable name to a system architecture, in ways that hold up under real-world conditions. The sources here converge on that theme from many angles.

At the smallest scale, craft shows up in the choices programmers make about what to keep and what to discard. [Matt Smith's argument against reflexive destructuring](/reading/2026-07/2026-07-16t043206-i-stopped-destructuring-everything) is a clean example: defaulting to any pattern without reading the tradeoff optimizes for writing code rather than the people who will read it next. The same logic runs through [the case for deep modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules), where small, stable interfaces hiding large implementations reduce the cognitive surface area that every future reader must carry. And [the SRP piece](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle) makes an analogous point about design principles themselves: misreading "single responsibility" as "do only one thing" produces over-granular classes that increase, not decrease, cognitive load.

Craft at the architecture level means matching structure to actual purpose. [The vertical codebase argument](/reading/2026-07/2026-07-04t141323-the-vertical-codebase) holds that organizing frontend code by domain rather than by technical layer improves cohesion and discoverability. [The Angular composition piece](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to) makes the same move in component design: a component with dozens of inputs is a signal that concerns have been collapsed together instead of separated. [Architecture diagrams](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams) carry their own craft demands; unlabeled nodes and overloaded master diagrams are not just aesthetic failures but communication failures.

Craft also lives in the systems a team builds around its code. [The shell tricks guide](/reading/2026-04/2026-04-30t231027-munificentcraftinginterpreters) and [the Jujutsu review workflow](/reading/2026-05/2026-05-31t164252-reviewing-large-changes-with-jujutsu) are both expressions of the same principle: the right tooling makes careful work cheaper, so it actually gets done. [Git log diagnostics before reading a codebase](/reading/2026-06/2026-06-18t024208-the-git-commands-i-run-before-reading-any-code) and [the Rails audit process](/reading/2026-06/2026-06-18t090801-how-i-audit-a-legacy-rails-codebase-in-the-first-week) treat situational awareness as a precondition for any intervention, not an afterthought. [The unwritten laws piece](/reading/2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering) captures this disposition in aphorism form: roll back before debugging, treat every external dependency as a future outage.

There is a recurring tension between speed and sustainability. [The idiot index for code](/reading/2026-06/2026-06-22t000701-the-idiot-index-for-code) frames over-engineered code as low-value work in the same way inflated manufacturing costs signal inefficiency. But [the AI code quality piece](/reading/2026-05/2026-05-22t091746-when-code-is-cheap-does-quality-still-matter) inverts the concern: AI lowers the cost of producing code without lowering the cost of owning it, so taste and judgment matter more, not less, when generation is cheap. [Vibe coding criticism](/reading/2026-05/2026-05-14t223612-the-perils-of-ai-to-the-software-engineering-profession), [the custodian mindset warning](/reading/2026-08/2026-08-05t072544-use-your-brain-engineering-standards-in-the-age-of-llms), and [the "meat proxy" essay](/reading/2026-08/2026-08-03t025839-dont-be-a-meat-proxy) all point at the same failure mode: shipping output you do not understand is not speed, it is deferred cost with no payment plan.

The craft of communication is as much part of engineering as the craft of code. [Senior developers](/reading/2026-05/2026-05-13t060018-why-senior-developers-fail-to-communicate-their-expertise) often fail not because they lack skill but because they translate complexity into the wrong register for their audience. [Tacit knowledge](/reading/2026-05/2026-05-19t110710-the-tacit-dimension-why-your-best-engineers-cant-tell-you) compounds this: the most valuable engineering judgment, pattern recognition built from experience, is structurally difficult to articulate and can only be transmitted through sustained collaboration.

Finally, the sources on optimization ([5x blur speedup](/reading/2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs), [Zod memory reduction](/reading/2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude), [TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time)) illustrate craft at its most precise: understanding the system well enough to find the lever that matters, rather than optimizing in directions that [do not change outcomes in practice](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter). The craft is in knowing which performance gain is real.
