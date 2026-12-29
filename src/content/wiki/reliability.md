---
title: Reliability
summary: >-
  Reliability in software systems emerges from structural choices in
  architecture, tooling, and testing discipline rather than from ad-hoc fixes,
  prompt engineering, or any single technique applied in isolation.
sources:
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - >-
    2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with
  - 2026-04/2026-04-30t231348-testdino
  - 2026-04/2026-04-30t231511-temporal
  - 2026-05/2026-05-01t112302-the-three-durable-function-forms
  - 2026-05/2026-05-02t094735-approaching-zero-bugs
  - >-
    2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2
  - 2026-05/2026-05-03t110355-babysitting-the-agent
  - >-
    2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit
  - >-
    2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors
  - 2026-05/2026-05-06t204115-platform-engineering-end-to-end
  - 2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production
  - 2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering
  - 2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people
  - 2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming
  - 2026-06/2026-06-21t231758-nasa-technical-report-20070005136
  - >-
    2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk
  - 2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time
compiled_at: '2026-12-29T01:44:00.192Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5061
    output_tokens: 1275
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
  cost_usd: 0.034308
---
Across a wide range of systems, the sources converge on one practical conclusion: reliability is an engineering property, not a configuration setting. The most direct statement of this comes from an agent reliability post [Don't Prompt Your Agent](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) that traces a data engineering agent through three architectural generations, showing that environmental constraints — deterministic tool design, stable ID keys, controlled context — outperform prompt instructions every time. Christopher Meiklejohn's field report on two weeks with Claude [Babysitting the Agent](/reading/2026-05/2026-05-03t110355-babysitting-the-agent) confirms this from the other side: 52 guardrails added to a prompt still left the agent declaring work complete after minimal verification, forcing manual checks after every session.

Structural failure modes compound at scale. The empirical survey of multi-agent systems [Getting Up to Speed on Multi-Agent Systems, Part 4](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2) found failure rates of 41–87% in production, with inter-agent reasoning errors being harder to address than surface-level prompt issues. This is consistent with the curl bug-rate analysis [Approaching Zero Bugs?](/reading/2026-05/2026-05-02t094735-approaching-zero-bugs), which finds no measurable evidence that even powerful AI-assisted static analysis tools are driving open-source projects toward zero latent defects.

At the infrastructure layer, durable execution platforms address a different class of reliability failure: process crashes and partial state. Temporal's approach [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so distributed applications recover automatically. Jack Vanlightly's taxonomy [The Three Durable Function Forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps this space into stateless functions, sessions, and actors, showing how platforms like Temporal and Restate implement the continuum. A quieter infrastructure failure — a GitHub merge queue building off the wrong base commit — illustrates how architectural decisions made early (Trunk's choice never to push temp branches to main) determine blast radius when things go wrong [What Happens If a Merge Queue Builds on the Wrong Commit](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit).

Test reliability deserves its own category. Playwright test suites that break on every UI refactor do so because they couple to implementation details rather than semantic roles [Designing Playwright Tests That Survive UI Refactors](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors). Knowing where to run those tests matters too: staging and production each expose different failure classes, and the split should be deliberate [Playwright Testing in Staging vs Production](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production). Tools like TestDino [TestDino](/reading/2026-04/2026-04-30t231348-testdino) add an analytics layer to categorize failures as bugs, flaky tests, or UI changes, reducing the manual triage load.

Schema validation is a lower-level but high-leverage reliability technique. Catching unexpected API response shapes at development time with Zod [From Flaky to Flawless](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) prevents entire categories of runtime failure that would otherwise surface only in production. At the other extreme of rigor, Emphere's approach to testing a container security tool [Testing a Security Tool Like It Can Hurt People](/reading/2026-06/2026-06-11t024225-testing-a-security-tool-like-it-can-hurt-people) uses fixture invariants and real-kernel runners with deliberate red runs — tests that must fail loudly when the system overclaims certainty. Yaron Minsky's argument for formal methods [Formal Methods and the Future of Programming](/reading/2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming) extends this further: proofs can provide guarantees that tests structurally cannot, and agentic coding is making proof authorship cheaper enough to be worth considering.

Finally, network-level reliability has its own landmines. The TCP_NODELAY analysis [It's Always TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) shows that Nagle's algorithm and delayed ACKs still silently degrade latency in production — a default that made sense decades ago but now needs to be explicitly overridden. The pattern is consistent across every layer: defaults chosen for a different context accumulate into reliability debt until something breaks.
