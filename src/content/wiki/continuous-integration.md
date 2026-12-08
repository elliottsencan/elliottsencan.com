---
title: Continuous integration
summary: >-
  The practice of merging, validating, and gating code changes automatically —
  covering test design, flakiness management, merge queue safety, infrastructure
  choices, and AI-assisted triage at scale.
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
compiled_at: '2026-12-08T06:03:46.942Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4223
    output_tokens: 1085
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
  cost_usd: 0.028944
---
Continuous integration spans more than a build trigger. The sources here show it operating across several distinct layers: how test suites are designed, how failures are categorized, how merge queues handle concurrent changes safely, how the underlying orchestration infrastructure is built, and how AI tooling is beginning to shoulder triage work.

Test design is foundational. [Currents on UI refactors](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors) argues that suites break during refactors not primarily because of selector choice but because tests couple to implementation details like CSS classes and DOM structure rather than semantic roles and accessible names. The same team offers a decision framework for [splitting tests between staging and production](/reading/2026-05/2026-05-15t120337-playwright-testing-in-staging-vs-production), since not all flows belong in the same environment. [Jakob Norlin](/reading/2026-07/2026-07-13t233457-playwright-on-github-actions-the-setup-that-actually-runs) adds a practical layer: caching browser binaries and scoping browser targets by CI event can cut run times from over three minutes to under five on a single runner.

Flakiness and failure classification remain persistent CI costs. [TestDino](/reading/2026-04/2026-04-30t231348-testdino) addresses this with an analytics layer that auto-categorizes Playwright failures as bugs, flaky tests, or UI changes. At much larger scale, [Mendral's AI agent at PostHog](/reading/2026-04/2026-04-30t195531-what-ci-actually-looks-like-at-a-100-person-team) ingests billions of log lines across 575K weekly jobs to trace flaky tests to root causes and open fix PRs automatically.

Merge queue correctness is a less-discussed failure mode. [Trunk's post mortem](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) describes a GitHub bug that silently deleted thousands of lines from main branches by building temp branches off the wrong base commit. Their architectural decision to never push temp branches to main avoided the incident.

On infrastructure, [Depot's orchestrator](/reading/2026-05/2026-05-19t110000-building-ci-with-lambda-durable-functions) uses AWS Lambda durable functions in a two-layer hierarchy to run stateful, checkpointed CI scheduling without a long-lived process, an approach that trades traditional server cost for callback-driven coordination.

Policy enforcement at the merge boundary is another thread. [MarkdownLM's Lun tool](/reading/2026-04/2026-04-30t231319-markdownlm) blocks non-compliant code at the Git layer by querying a living knowledge base of architectural and security rules. [Vet](/reading/2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes) takes a complementary angle, reviewing AI agent diffs against conversation history to catch silently skipped tests or swapped-in fake data before they merge. [AST-based linting and LLM-assisted checks](/reading/2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters) can enforce DB-layer ownership rules the same way.

Security is a CI concern too. [Compromised SAP-ecosystem npm packages](/reading/2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing) show that supply chain attacks can abuse CI-adjacent tooling like VS Code configs as persistence vectors, making dependency validation part of the pipeline's threat surface.

The platform layer itself is under scrutiny. [David Bushell](/reading/2026-05/2026-05-10t205349-github-is-sinking) documents GitHub's reliability decline and argues for migration to alternatives. [Mat Duggan's forge wishlist](/reading/2026-06/2026-06-23t231556-if-i-could-make-my-own-github) independently calls for pre-commit remote CI and signed, offline-usable Actions as table-stakes features that current platforms handle poorly.
