---
title: Developer tooling
summary: >-
  The tools, libraries, and workflows developers use to write, test, ship, and
  maintain software — spanning version control, testing, AI coding assistants,
  shell utilities, and platform infrastructure.
sources:
  - 2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis
  - 2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit
  - >-
    2026-04/2026-04-29t172018-how-to-build-scalable-web-apps-with-openais-privacy-filter
  - >-
    2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with
  - 2026-04/2026-04-30t230919-dmytro-mezhenskyi-udmezhenskyi-on-reddit
  - 2026-04/2026-04-30t231239-ibrahim-3dorchestrator-supaconductor
  - 2026-04/2026-04-30t231319-markdownlm
  - 2026-04/2026-04-30t231348-testdino
  - 2026-04/2026-04-30t231709-conductor
  - >-
    2026-04/2026-04-30t231815-shell-tricks-that-actually-make-life-easier-and-save-your
  - 2026-04/2026-04-30t231909-the-great-css-expansion
  - 2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base
  - 2026-04/2026-04-30t232126-lostwarriorknowledge-base
  - >-
    2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing
  - 2026-05/2026-05-03t105238-radar-or-the-missing-open-source-kubernetes-ui
  - >-
    2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit
  - >-
    2026-05/2026-05-04t231548-using-ssh-keys-to-make-connectivity-simpler-and-secure
  - >-
    2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors
  - 2026-05/2026-05-06t204115-platform-engineering-end-to-end
  - 2026-05/2026-05-10t205349-github-is-sinking
  - 2026-05/2026-05-11t155625-storybloqstorybloq
  - >-
    2026-05/2026-05-12t165232-seven-cool-javascript-libraries-you-should-know-about
  - >-
    2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio
  - >-
    2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning
  - >-
    2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box
  - 2026-05/2026-05-18t113714-yaml-thats-norway-problem
  - 2026-05/2026-05-18t222802-raellioctowiz
  - 2026-05/2026-05-27t181732-build-a-desktop-extension-with-mcpb
  - >-
    2026-05/2026-05-27t181744-ruby-vs-java-vs-typescript-my-experience-on-building-a
  - 2026-05/2026-05-28t140143-introducing-dynamic-workflows-in-claude-code
  - 2026-05/2026-05-31t164252-reviewing-large-changes-with-jujutsu
  - 2026-05/2026-05-31t164554-jj-vcsjj
  - >-
    2026-06/2026-06-10t223404-how-to-read-distributed-traces-when-you-didnt-write-the-code
  - 2026-06/2026-06-11t023056-what-we-built-in-2-weeks-zerostack
  - 2026-06/2026-06-11t023723-gi-dellavzerostack
  - 2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams
  - 2026-06/2026-06-17t075738-gunnargray-devunicode-animations
  - 2026-06/2026-06-17t075816-matt-palmer
  - 2026-06/2026-06-18t024208-the-git-commands-i-run-before-reading-any-code
  - 2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents
  - 2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes
  - 2026-06/2026-06-23t231556-if-i-could-make-my-own-github
  - 2026-06/2026-06-23t232444-repowise-devrepowise
  - 2026-06/2026-06-25t195020-strands-agents
  - >-
    2026-06/2026-06-30t213959-why-css-style-queries-are-a-bigger-deal-than-you-think
  - >-
    2026-07/2026-07-15t030225-ban-commitstransactions-using-ast-analysis-and-linters
  - >-
    2026-07/2026-07-16t080520-the-descent-what-happened-to-the-frontend-while-you-werent
  - 2026-07/2026-07-20t215754-stop-using-opencode
  - 2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades
  - >-
    2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test
compiled_at: '2026-12-29T01:36:09.811Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 15060
    output_tokens: 1785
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
  cost_usd: 0.071955
---
Developer tooling covers the full range of instruments that shape how software gets built: version control systems, testing frameworks, shell utilities, build pipelines, API abstraction layers, and increasingly, AI-augmented workflows. The sources here span all of those layers, and a few tensions run through them consistently — about abstraction level, security posture, and what it costs to reach for the next convenient tool.

On version control, [Jujutsu](/reading/2026-05/2026-05-31t164554-jj-vcsjj) offers a Git-compatible alternative that auto-commits the working copy, records conflicts as first-class objects, and auto-rebases descendants on history rewrites. A [practical workflow for large PRs](/reading/2026-05/2026-05-31t164252-reviewing-large-changes-with-jujutsu) shows how duplicating a change and squashing files into an empty parent commit can replace ad-hoc stash juggling. Meanwhile, [David Bushell argues](/reading/2026-05/2026-05-10t205349-github-is-sinking) that GitHub's reliability has degraded enough to warrant moving to Codeberg, Forgejo, or self-hosted forges, and [a companion wishlist](/reading/2026-06/2026-06-23t231556-if-i-could-make-my-own-github) details what a better forge would look like: pre-commit remote CI, stacked PRs as first-class citizens, nuanced approvals, and a self-hostable footprint. A [Trunk post-mortem](/reading/2026-05/2026-05-03t150555-what-happens-if-a-merge-queue-builds-on-the-wrong-commit) illustrates a concrete GitHub merge queue bug that silently deleted thousands of lines by building temp branches from the wrong base commit, and explains why never pushing temp branches to main avoided the incident.

Shell fluency remains a foundation. [Shell tricks](/reading/2026-04/2026-04-30t231815-shell-tricks-that-actually-make-life-easier-and-save-your) covering Readline bindings, history search, brace expansion, and `set -euo pipefail` safeguards are still worth internalizing regardless of what orchestration layer sits above. At the VCS diagnostic layer, [five git log commands](/reading/2026-06/2026-06-18t024208-the-git-commands-i-run-before-reading-any-code) — covering churn hotspots, bus factor, bug clusters, velocity trends, and firefighting frequency — can characterize a codebase's risk profile before reading a single file.

Testing has two distinct problem clusters. The first is reliability: [TestDino](/reading/2026-04/2026-04-30t231348-testdino) adds an AI reporting layer over Playwright that auto-categorizes failures as bugs, flaky tests, or UI changes. The second is coupling: [Playwright test design](/reading/2026-05/2026-05-05t135218-designing-playwright-tests-that-survive-ui-refactors) argues that suites break during refactors not because of selector choices alone but because tests bind to CSS classes and DOM structure rather than semantic roles and accessible names. [Agentic AI testing](/reading/2026-08/2026-08-13t140446-agentic-ai-testing-what-it-means-for-your-playwright-test) frames a spectrum from fully specified to fully adaptive test execution, with AI agents suited to exploration and debugging more than to regression.

Runtime validation tightens developer feedback loops in different ways. [Zod with a custom RxJS operator in Angular](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) catches unexpected backend response shapes at dev time before they cause runtime errors. The [JavaScript library survey](/reading/2026-05/2026-05-12t165232-seven-cool-javascript-libraries-you-should-know-about) covers Zod alongside Knip, Biome, Orval, ts-pattern, Nuqs, and Ofetch — each small and focused, covering dead-code detection, formatting, OpenAPI client generation, and type-safe pattern matching.

Platform tooling abstractions continue to proliferate. [Radar](/reading/2026-05/2026-05-03t105238-radar-or-the-missing-open-source-kubernetes-ui) is an open-source single-binary Kubernetes UI unifying topology, Helm, GitOps, and audits across clusters. [Conductor](/reading/2026-04/2026-04-30t231709-conductor) wraps QuickBooks Desktop in a fully-typed Python, Node.js, and REST layer that abstracts away qbXML and SOAP. [Platform engineering end-to-end](/reading/2026-05/2026-05-06t204115-platform-engineering-end-to-end) covers the rationale, staffing, and success metrics for internal developer platforms generally.

AI-augmented tooling is expanding fastest. [The Databricks AI Dev Kit](/reading/2026-04/2026-04-27t113526-databricks-solutionsai-dev-kit) brings Databricks expertise to AI coding assistants via an MCP server, markdown skills, and a Python core library. [Storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq) persists AI session context across coding sessions through a `.story/` directory. [MarkdownLM](/reading/2026-04/2026-04-30t231319-markdownlm) centralizes architectural rules and blocks non-compliant code at the Git layer. [Vet](/reading/2026-06/2026-06-23t212845-vet-catch-your-coding-agents-mistakes) catches AI agent mistakes by reading conversation history alongside diffs. [Latchkey](/reading/2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents) injects credentials into agent calls locally without exposing raw tokens.

Security is not orthogonal. [Compromised SAP npm packages](/reading/2026-05/2026-05-01t102345-sap-related-npm-packages-compromised-in-credential-stealing) used Claude Code and VS Code configs as persistence vectors. [Running Claude Code inside Docker's sbx sandbox](/reading/2026-05/2026-05-18t095002-if-youre-running-claude-code-please-run-it-in-a-box) is argued as a minimum precaution when using auto-approve mode. [OpenCode's security critique](/reading/2026-07/2026-07-20t215754-stop-using-opencode) documents prompt-cache-busting design, broken TUI interactions, and a default posture that connects remote LLMs to a local shell with minimal configuration.

Across the sources, the recurring pattern is the same: a tool adds an abstraction that solves a real pain point, then becomes a surface for coupling, complexity, or attack. The craft is knowing which abstractions hold and at what cost.
