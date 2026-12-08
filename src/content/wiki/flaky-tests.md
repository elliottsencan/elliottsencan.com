---
title: Flaky tests
summary: >-
  Flaky tests fail non-deterministically, polluting CI signal and burning
  engineering time; sources across CI tooling, Playwright configuration, and
  AI-generated test patterns converge on causes and mitigations.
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
compiled_at: '2026-12-08T06:06:58.570Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 3137
    output_tokens: 688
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
  cost_usd: 0.019731
---
A flaky test is one that produces inconsistent results across runs without any change to the code under test. At scale the cost compounds quickly. [Mendral's CI agent at PostHog](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team) processes 575K weekly CI jobs and 33M test executions; tracing flaky tests to root causes is one of its primary functions, handled by ingesting billions of log lines and opening fix PRs automatically.

Test design is the upstream cause most often cited. [Currents on surviving UI refactors](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors) argues that tests break and flake not because of selector choice alone but because they couple to implementation details like CSS classes, DOM structure, and element position rather than to semantic roles, labels, and accessible names that remain stable across refactors. [Playwright staging vs production](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production) adds environment inconsistency as a separate source: tests that pass in staging can fail in production due to data state, network conditions, or configuration drift.

AI-generated tests introduce their own flakiness vectors. [How To Test Frontend](/reading/2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests) documents patterns like over-mocking and writing tests to match a buggy implementation rather than intended behavior, both of which produce tests that pass or fail for the wrong reasons. [Agentic AI testing](/reading/2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test) frames agent-driven test generation around bounded autonomy levels precisely to avoid uncontrolled test expansion that tends to compound flakiness.

On the operational side, [TestDino](/reading/2026-04/2026-04-30t231348-testdino) auto-categorizes failures into bugs, flaky tests, and UI changes, claiming to save 6-8 hours weekly by separating signal from noise. [Playwright on GitHub Actions](/reading/2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs) addresses a related pressure: slow runs that push engineers toward skipping reruns, compounding the tolerance for intermittent failures, by cutting run time under five minutes through caching and parallelism tuning.
