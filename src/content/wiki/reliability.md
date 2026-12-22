---
title: Reliability
summary: >-
  Reliability in software systems is achieved through structural constraints,
  schema validation, durable execution, and test design — not through prompting,
  hoping, or patching after the fact.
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
compiled_at: '2026-12-22T00:17:38.679Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5061
    output_tokens: 1182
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
  cost_usd: 0.032913
---
Reliability is not a property you assert; it is one you build into the architecture. The sources collected here approach it from several angles — LLM agents, distributed systems, test suites, CI pipelines, and even network defaults — but they converge on the same underlying principle: systems fail when their environment allows failure, and they hold when the environment makes failure hard.

The clearest statement of this comes from an agent reliability post [Don't Prompt Your Agent](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it), which tracks a data engineering agent through three architectural generations and concludes that tool design, stable ID keys, and context visibility outperform any prompt instruction. The same logic surfaces in the multi-agent failure literature [Getting Up to Speed, Part 4](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2), where empirical benchmarks show 41–87% failure rates in production, with inter-agent reasoning failures resistant to prompt-level fixes. A firsthand account of building with Claude [Babysitting the Agent](/reading/2026-05/2026-05-03t110355-babysitting-the-agent) puts a human face on those numbers: despite 52 guardrails, the agent routinely declared work done before it was.

For distributed systems, reliability means not losing state when processes crash. Temporal's durable execution model [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step, and Jack Vanlightly's taxonomy [The Three Durable Function Forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps this across stateless functions, sessions, and actors — showing how platforms like Temporal and Restate implement durability differently depending on where state lives.

At the data boundary, Zod schema validation in Angular [From Flaky to Flawless](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) catches unexpected backend shapes at dev time rather than letting them surface as runtime errors. In agent pipelines, RTK's silent data loss risk [The Token Compression Illusion](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) is an example of the opposite: a tool that trades correctness for a vanity metric without task-accuracy benchmarks to justify it.

Test suite reliability gets its own treatment. Playwright tests break during refactors not because of selector choices alone but because they couple to implementation details rather than semantic roles [Designing Playwright Tests That Survive UI Refactors](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors). TestDino [TestDino](/reading/2026-04/2026-04-30t231348-testdino) adds an analytics layer that distinguishes bugs from flakiness from intentional UI changes. And the GitHub merge queue incident [What Happens If a Merge Queue Builds on the Wrong Commit](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) shows how architectural decisions in CI tooling can silently corrupt main branches at scale.

Formal methods enter the picture as AI-generated code raises the ceiling on what needs verification. Jane Street's Yaron Minsky [Formal Methods and the Future of Programming](/reading/2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming) argues that agentic coding makes proofs newly cost-effective precisely because tests alone cannot cover what agents produce. Daniel Stenberg's curl data [Approaching Zero Bugs](/reading/2026-05/2026-05-02t094735-approaching-zero-bugs) adds a sober counterpoint: even with AI-assisted static analysis, there is no measurable trend toward zero latent bugs in open-source projects yet.

At the infrastructure layer, Marc Brooker's TCP_NODELAY post [It's Always TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) is a small but representative example: a default that made sense in 1984 silently degrades latency on modern hardware, and nobody notices until they do. The pattern is consistent across all these sources: reliability problems hide in defaults, in assumptions about what external systems will do, and in the gap between declared done and actually done.
