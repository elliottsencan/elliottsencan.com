---
title: Flaky tests
summary: >-
  Tests that produce inconsistent pass/fail results without code changes,
  creating noise in CI pipelines, masking real bugs, and consuming significant
  engineering time to triage and fix.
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
compiled_at: '2026-12-01T08:28:13.242Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 3137
    output_tokens: 736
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
  cost_usd: 0.020451
---
A flaky test is one that fails non-deterministically: same code, same inputs, different results across runs. The cost compounds at scale. At PostHog, Mendral's CI agent processes 575K weekly jobs and 33M test executions [CI at scale](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team); at that volume, even a small flakiness rate fills triage queues and trains engineers to ignore red CI signals, which is exactly when real failures get missed.

Two structural causes recur across sources. First, tests that couple to implementation details rather than stable semantics. The Currents team argues that Playwright suites break during UI refactors not because of selector choice alone, but because tests bind to CSS classes, DOM position, or internal structure rather than accessible names and semantic roles [designing-playwright-tests](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors). Second, environment inconsistency. Tests that behave differently between staging and production introduce a category of flakiness tied to data state, network behavior, and third-party service availability [playwright-staging-vs-production](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production).

AI-generated tests introduce a third structural cause: tests written to match a buggy implementation rather than intended behavior, over-mocked dependencies that mask real integration failures, and happy-path bias that leaves edge cases untested [ai-frontend-test-smells](/reading/2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests). These patterns produce tests that pass reliably on broken code and fail unpredictably when real behavior changes.

On the operational side, TestDino auto-categorizes failures as bugs, flaky tests, or UI changes to reduce manual triage [TestDino](/reading/2026-04/2026-04-30t231348-testdino), and Mendral's agent goes further by tracing flaky tests to root causes and opening fix PRs automatically. Infrastructure tuning, such as caching browser binaries and tuning parallelism as described for GitHub Actions [playwright-github-actions](/reading/2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs), reduces timing-sensitive flakiness by making runs faster and more consistent. Agentic AI testing approaches may eventually handle exploratory and regression work where flakiness is hardest to anticipate [agentic-ai-testing](/reading/2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test), though the autonomy trade-offs are still being worked out.
