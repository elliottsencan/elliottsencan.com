---
title: Flaky tests
summary: >-
  Tests that produce inconsistent results across runs without code changes,
  flaky tests erode CI reliability, obscure real failures, and have prompted
  both tooling and AI-assisted approaches to detection and triage.
sources:
  - 2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team
  - 2026-04/2026-04-30t231348-testdino
  - >-
    2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors
  - 2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production
  - >-
    2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests
  - >-
    2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs
  - >-
    2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test
compiled_at: '2026-12-22T00:11:34.178Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 3137
    output_tokens: 715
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
  cost_usd: 0.020136
---
A flaky test passes on one run and fails on another under identical conditions. The inconsistency is the problem: once a suite is known to flake, engineers start ignoring red CI builds, and the signal that tests are supposed to provide collapses.

The sources point to two distinct root causes. The first is coupling tests to implementation details rather than stable semantics. [Currents](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors) argues that Playwright suites break during UI refactors primarily because selectors target CSS classes, DOM structure, or position instead of accessible names and semantic roles. Tests written that way are fragile by construction, not by accident. AI-generated tests compound this: [How To Test Frontend](/reading/2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests) documents patterns like over-mocking and tests written to match a buggy implementation, both of which produce suites that are simultaneously brittle and misleading.

The second cause is environmental: timing issues, test ordering, and infrastructure variability. At PostHog's scale of 575K weekly CI jobs and 33 million test executions, [Mendral](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team) describes flaky tests as a triage burden significant enough to warrant an AI agent that ingests log data, traces failures to root causes, and opens fix PRs automatically. [TestDino](/reading/2026-04/2026-04-30t231348-testdino) takes a similar analytics approach, auto-categorizing failures as bugs, flaky tests, or UI changes to reduce the manual triage time teams spend diagnosing which category a given red run falls into.

Environment configuration also matters. [Currents on staging vs. production](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production) notes that environment-specific variability is a real source of inconsistent results, and that the choice of where to run tests carries operational implications beyond just coverage. [Jakob Norlin](/reading/2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs) addresses the infrastructure side, showing that poorly configured parallelism and uncached browser binaries on GitHub Actions inflate run times in ways that make transient failures harder to distinguish from genuine ones.

The through-line is that flakiness is not one problem. Selector strategy, AI code generation habits, CI infrastructure, and environment parity each contribute independently, and fixing one without the others leaves the suite unreliable.
