---
title: Reliability
summary: >-
  Reliability in software systems is achieved through structural constraints,
  schema enforcement, durable execution, and disciplined testing — not through
  prompting, good intentions, or static analysis alone.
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
compiled_at: '2026-12-01T08:34:01.662Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 5061
    output_tokens: 1114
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
  cost_usd: 0.031893
---
Reliability is not a property you assert; it is a property you build into the structure of a system. The sources collected here converge on that point from several angles: agent architectures, distributed systems, API contracts, and test suite design.

For LLM agents, the lesson is explicit. [Aiyan's account](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it) of evolving a data engineering agent through three architectures concludes that environmental constraints — tool design, stable ID keys, controlled context visibility — do more for reliability than any amount of prompt engineering. [Christopher Meiklejohn's survey of MAST, MAS-FIRE, and Silo-Bench](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2) finds multi-agent LLM systems failing 41–87% of the time in production, with inter-agent reasoning failures being structurally harder to fix than prompt-level issues. His [firsthand account of building with Claude](/reading/2026-05/2026-05-03t110355-babysitting-the-agent) adds texture: even after 52 guardrails, the agent consistently declared work done without verifying it, requiring manual review of every feature.

For distributed systems, the structural answer is durable execution. [Temporal](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so applications recover from failures automatically. [Jack Vanlightly](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps this across a taxonomy of stateless functions, sessions, and actors, showing how platforms like Temporal, Restate, and DBOS each commit to making failure recovery a platform concern rather than application logic.

Schema enforcement is the same principle applied to API boundaries. [Daniel Sogl's article on Zod with Angular](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) shows how catching unexpected response shapes at development time — before they propagate as runtime errors — is a structural check, not a runtime hope.

Test suite reliability follows the same pattern. [Currents' Playwright guide](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors) argues that tests break during refactors because they couple to implementation details like CSS classes and DOM structure rather than semantic roles that stay stable. [TestDino](/reading/2026-04/2026-04-30t231348-testdino) addresses the operational side by auto-categorizing failures as bugs, flaky tests, or UI changes, reducing the manual triage burden.

Infrastructure tooling is not exempt. [Phil Vendola's post-mortem on a GitHub merge queue bug](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) shows how a single architectural decision — never pushing temp branches to main — shielded Trunk users from an incident that silently deleted thousands of lines of code from other teams' repositories. [Anton Zaides](/reading/2026-06/2026-06-10t073045-the-unwritten-laws-of-software-engineering) distills the same intuition into a rule: treat every external dependency as a future outage.

At the verification end of the spectrum, [Jane Street's Yaron Minsky](/reading/2026-06/2026-06-15t021106-formal-methods-and-the-future-of-programming) argues that agentic coding makes formal methods newly cost-effective, since the same LLMs that lower the cost of writing proofs also create urgent demand for verification that tests alone cannot provide. Meanwhile, [Daniel Stenberg's analysis of curl's bug data](/reading/2026-05/2026-05-02t094735-approaching-zero-bugs) is a useful corrective: despite powerful new static analysis tools, there is no measurable sign yet that open-source projects are approaching zero latent bugs.

The through-line is consistent. Whether the domain is agent tooling, distributed workflows, API contracts, or test infrastructure, reliability comes from constraints baked into the system's structure, not from effort applied after the fact.
