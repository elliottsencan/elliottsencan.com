---
title: Continuous integration
summary: >-
  Continuous integration connects code authoring to production through automated
  build, test, and merge pipelines; recent sources cover infrastructure design,
  test reliability, security exposure, and AI-assisted triage at scale.
sources:
  - 2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team
  - 2026-04/2026-04-30t231319-markdownlm
  - 2026-04/2026-04-30t231348-testdino
  - >-
    2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing
  - >-
    2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit
  - >-
    2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors
  - 2026-05/2026-05-10t205349-github-is-sinking
  - 2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production
  - 2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions
  - 2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes
  - 2026-06/2026-06-23t231556-if-i-could-make-my-own-github
  - >-
    2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs
  - >-
    2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters
compiled_at: '2026-12-22T00:08:18.839Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4223
    output_tokens: 1044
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
  cost_usd: 0.028329
---
At its core, continuous integration is the practice of merging code frequently and running automated checks on every change. The machinery behind that deceptively simple goal has grown considerably more complex as teams scale.

Infrastructure design decisions have outsized consequences. Depot built their CI orchestrator on AWS Lambda durable functions, using a two-layer Run/Workflow Lambda hierarchy and callback-driven job coordination to run stateful pipelines without a long-lived process [Building CI with Lambda durable functions](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions). Merge queue integrity is equally load-bearing: a GitHub bug that built temp branches off the wrong base commit silently deleted thousands of lines from main branches; Trunk avoided the incident by never pushing temp branches to main at all [What Happens If a Merge Queue Builds on the Wrong Commit](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit).

Test quality sets the ceiling on how much CI actually catches. Playwright suites break during UI refactors not because of selector choices alone, but because tests couple to implementation details like CSS classes and DOM structure rather than semantic roles and accessible names [Designing Playwright Tests That Survive UI Refactors](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors). Deciding where tests run matters too: staging and production each carry different tradeoffs for which flows belong where [Playwright Testing in Staging vs Production](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production). Caching browser binaries and tuning worker parallelism can cut GitHub Actions runs from over three minutes to under five on a single runner [Playwright on GitHub Actions: The setup that actually runs fast](/reading/2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs).

At scale, AI is increasingly inserted into the pipeline. PostHog runs 575,000 weekly CI jobs and 33 million test executions; Mendral's AI agent ingests the resulting log volume, traces flaky tests to root causes, and opens fix PRs automatically [What CI Actually Looks Like at a 100-Person Team](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team). TestDino applies a similar model at the reporting layer, auto-categorizing Playwright failures as bugs, flaky tests, or UI changes [TestDino](/reading/2026-04/2026-04-30t231348-testdino). Vet takes a narrower scope, reviewing AI-generated diffs against the agent's conversation history to catch silently skipped tests or swapped-in fake data before merge [Vet: Catch your coding agent's mistakes](/reading/2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes).

Security and policy enforcement are increasingly pushed into the pipeline itself. MarkdownLM's Lun tool blocks non-compliant code at the Git layer before it merges [MarkdownLM](/reading/2026-04/2026-04-30t231319-markdownlm). Separately, AST-based tests and linter plugins can enforce architectural rules like banning manual database commits across a codebase [Ban commits/transactions using AST analysis and linters](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters). These gate-at-merge strategies reduce the blast radius of policy violations without relying on code review catching them. Supply chain risk enters through the same pipeline: compromised npm packages have used CI execution environments to harvest cloud secrets and exfiltrate them via GitHub [SAP-Related npm Packages Compromised in Credential-Stealing Supply Chain Attack](/reading/2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing).
