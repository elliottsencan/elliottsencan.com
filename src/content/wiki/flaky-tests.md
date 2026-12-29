---
title: Flaky tests
summary: >-
  Tests that pass and fail non-deterministically, flaky tests erode CI trust,
  slow triage, and compound at scale — with causes ranging from environment
  coupling to AI-generated code smells and unstable selectors.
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
compiled_at: '2026-12-29T01:37:59.600Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 3137
    output_tokens: 648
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
  cost_usd: 0.019131
---
A flaky test is one that produces inconsistent results across runs without any change to the code under test. At small scale this is a nuisance; at scale it becomes a structural problem. PostHog runs 575K weekly CI jobs and 33M test executions, and Mendral's AI triage agent spends a significant portion of its work tracing flaky tests to root causes and opening automated fix PRs [What CI Actually Looks Like at a 100-Person Team](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team). The volume makes manual triage economically untenable.

One common source of flakiness in browser test suites is selector brittleness. Tests that couple to CSS classes, DOM nesting, or element position break whenever the UI is restructured, even if the product behavior is unchanged. The fix is to target semantic roles, accessible names, and labels — attributes that reflect intent rather than implementation [Designing Playwright Tests That Survive UI Refactors](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors).

AI-generated tests introduce a related pattern: code that passes against a buggy implementation because it was written to match observed behavior rather than intended behavior [Code Smells when you get AI to write your Frontend Tests](/reading/2026-06/2026-06-22t185420-code-smells-when-you-get-ai-to-write-your-frontend-tests). Such tests are not strictly flaky, but they are fragile in a similar way — they break or mislead whenever the implementation drifts.

Environment mismatch is another driver. Tests that run cleanly in staging may behave differently in production due to live data, timing, or third-party dependencies [Playwright Testing in Staging vs Production](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production). Tooling like TestDino addresses the detection side by auto-categorizing failures as bugs, flaky tests, or UI changes, aiming to reduce triage time [TestDino](/reading/2026-04/2026-04-30t231348-testdino).

Mitigation strategies converge on a few principles: target stable semantic anchors in selectors, isolate tests from environment state, and invest in automated classification so flaky failures do not block deploys or erode confidence in the suite as a whole.
