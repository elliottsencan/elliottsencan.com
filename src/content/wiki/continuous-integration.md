---
title: Continuous integration
summary: >-
  CI pipelines are increasingly complex systems of their own, shaped by merge
  queue semantics, test reliability, infrastructure architecture, and
  AI-assisted triage — with security and platform stability as silent
  dependencies.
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
compiled_at: '2026-12-29T01:34:53.082Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4223
    output_tokens: 1090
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
  cost_usd: 0.029019
---
Continuous integration has expanded well beyond "run tests on push." The sources here trace several distinct pressure points: infrastructure reliability, test suite design, platform trust, and AI tooling entering the loop.

At scale, CI becomes a data problem. Mendral's AI triage agent at PostHog processes 575K weekly jobs and 33M test executions [What CI Actually Looks Like at a 100-Person Team](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team), ingesting billions of log lines to surface flaky test root causes and open fix PRs automatically. That kind of volume makes manual triage impractical, which is what tools like [TestDino](/reading/2026-04/2026-04-30t231348-testdino) address at a smaller scale, auto-categorizing Playwright failures as bugs, flakiness, or UI changes.

Test reliability is its own discipline. Playwright suites break during UI refactors not primarily because of selector choice but because tests couple to implementation details like CSS classes and DOM structure rather than semantic roles and accessible names [Designing Playwright Tests That Survive UI Refactors](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors). Where tests run matters too: staging catches regressions early, but production testing surfaces issues that staging environments cannot replicate [Playwright Testing in Staging vs Production](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production). Caching browser binaries and scoping browser targets by CI event can cut GitHub Actions Playwright runs from over three minutes to under five on a single runner [Playwright on GitHub Actions](/reading/2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs).

The merge queue layer carries its own risks. A GitHub bug silently deleted thousands of lines from main branches by building temp branches off the wrong base commit [What Happens If a Merge Queue Builds on the Wrong Commit](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit), an incident Trunk avoided by never pushing temp branches to main. This kind of platform-layer failure feeds directly into broader skepticism about GitHub's reliability under Microsoft [GitHub is Sinking](/reading/2026-05/2026-05-10t205349-github-is-sinking), with some developers weighing migration to Codeberg, Forgejo, or self-hosted forges.

Infrastructure architecture also deserves attention. Depot's CI orchestrator uses AWS Lambda durable functions to run a stateful, checkpointed workflow scheduler without a long-lived process [Building CI with Lambda durable functions](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions), a pattern that trades simplicity for resilience at scale.

Security threads through all of it. Compromised SAP-ecosystem npm packages harvested cloud secrets and browser passwords, using GitHub as an exfiltration channel [SAP-Related npm Packages Compromised](/reading/2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing), which is exactly the dependency surface CI pipelines expand. Enforcement inside the pipeline is one mitigation: AST-based linters and LLM-assisted CI checks can ban manual DB commits and model leakage at merge time [Ban commits/transactions using AST analysis and linters](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters), while tools like MarkdownLM's Lun block non-compliant code at the Git layer before it merges [MarkdownLM](/reading/2026-04/2026-04-30t231319-markdownlm). AI-generated code adds another review gap; Vet reads an agent's conversation history alongside the diff to catch silently skipped tests or swapped-in fake data [Vet: Catch your coding agent's mistakes](/reading/2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes).
