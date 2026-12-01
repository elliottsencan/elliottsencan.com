---
title: Continuous integration
summary: >-
  CI pipelines have grown from simple build checks into layered systems managing
  test reliability, merge safety, infrastructure architecture, and supply chain
  security at scale.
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
compiled_at: '2026-12-01T08:25:01.939Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4223
    output_tokens: 1124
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
  cost_usd: 0.029529
---
At its core, continuous integration is the practice of merging code changes frequently and verifying them automatically. What the sources here collectively show is that CI has expanded well beyond that definition into a broader operational concern: test reliability, merge queue correctness, infrastructure design, security at the dependency layer, and increasingly, AI-assisted triage.

Test suites are where CI pipelines most visibly break down. Flaky tests are a primary culprit. [Mendral's Mendral Blog post](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team) describes PostHog running 575K weekly CI jobs and 33M test executions, at which point flakiness is not an edge case but a constant signal that needs automated triage rather than manual investigation. [TestDino](/reading/2026-04/2026-04-30t231348-testdino) takes a more modest angle, auto-categorizing Playwright failures as bugs, flaky tests, or UI changes to reduce per-engineer triage time. The Currents team argues that many apparent flakiness problems are actually design problems: tests that couple to CSS classes, DOM structure, or element position rather than semantic roles and accessible names will break on any UI refactor regardless of the runner environment ([Designing Playwright Tests That Survive UI Refactors](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors)). Their follow-up on [staging vs. production testing](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production) adds that where you run tests matters as much as how you write them.

Merge queue safety is a separate failure mode. [Trunk's post](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) documents a GitHub bug that silently deleted thousands of lines from main branches because temp branches were built off the wrong base commit. Their mitigation was architectural: never push temp branches to main. Relatedly, [Mat Duggan's forge wishlist](/reading/2026-06/2026-06-23t231556-if-i-could-make-my-own-github) calls for pre-commit remote CI and stacked PRs as first-class citizens, features that current tooling handles poorly. [David Bushell](/reading/2026-05/2026-05-10t205349-github-is-sinking) makes the more pointed argument that GitHub's reliability has degraded enough to warrant migration.

On the infrastructure side, [Depot's post](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) shows what it takes to build a CI scheduler that handles stateful, checkpointed workflows without a long-lived process, using AWS Lambda durable functions in a two-layer hierarchy. Performance tuning at a smaller scale appears in Playwright on GitHub Actions, which covers caching browser binaries and scoping targets by CI event to cut run times significantly.

Two sources extend CI into policy enforcement. [MarkdownLM's Lun tool](/reading/2026-04/2026-04-30t231319-markdownlm) blocks non-compliant code at the Git layer by querying a live knowledge base of architectural and security rules. A post on [AST-based linting](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters) advocates banning manual DB commits via flake8 plugins and LLM-assisted CI checks. Security enters from another angle: [the SAP npm supply chain attack](/reading/2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing) is a reminder that CI pipelines consume dependencies, and a poisoned package can harvest secrets from the CI environment itself. [Vet](/reading/2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes) addresses a newer risk: AI agents silently skipping tests or substituting fake data in ways that standard code review misses, requiring a tool that reads conversation history alongside the diff.
