---
title: API design
summary: >-
  Good API design minimizes surface area, hides complexity behind clear
  interfaces, and validates data at boundaries — principles that apply equally
  to library exports, component inputs, protocol layers, and serialization
  formats.
sources:
  - 2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis
  - >-
    2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with
  - 2026-04/2026-04-30t231412-form-model-design-angular-signal-forms
  - 2026-04/2026-04-30t231709-conductor
  - >-
    2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to
  - 2026-05/2026-05-04t231343-ai-likes-deep-modules
  - >-
    2026-05/2026-05-12t165232-seven-cool-javascript-libraries-you-should-know-about
  - 2026-05/2026-05-18t113714-yaml-thats-norway-problem
  - 2026-06/2026-06-13t081411-signals-the-push-pull-based-algorithm
  - 2026-06/2026-06-17t075738-gunnargray-devunicode-animations
  - 2026-07/2026-07-04t141323-the-vertical-codebase
  - >-
    2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude
compiled_at: '2026-12-08T06:01:59.753Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 8208
    output_tokens: 909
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
  cost_usd: 0.038259
---
The clearest statement of what makes an API good appears in [AI Likes Deep Modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules): small interfaces hiding large implementations. A deep module forces callers to know little about internals, which reduces cognitive load and makes the system easier to evolve. The opposite — shallow modules with wide, leaky interfaces — spreads implementation details across call sites.

This principle shows up concretely in component design. [A Better Way to Build Angular Components](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to) argues that components bloated with dozens of inputs are the UI equivalent of a shallow module: every caller must negotiate a sprawling surface. The fix is decomposition into directives and sub-components, so each concern encapsulates its own behavior and the public API shrinks to what actually needs to be exposed.

Boundary validation is the other lever. [From Flaky to Flawless](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) shows how Zod schema validation on incoming API responses catches shape mismatches at dev time before they propagate as runtime errors. The same library appears in [Seven Cool JavaScript Libraries](/reading/2026-05/2026-05-12t165232-seven-cool-javascript-libraries-you-should-know-about) and in [Reducing Zod's Memory Footprint](/reading/2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude), which details how Zod 4.5 cuts per-schema heap usage up to 10x — validation at the boundary is worth optimizing precisely because it runs constantly.

Data format choices bleed into API contracts. [YAML's Norway Problem](/reading/2026-05/2026-05-18t113714-yaml-thats-norway-problem) illustrates how implicit type coercion in a serialization format becomes a silent API bug: the country code NO parses as false in popular YAML libraries that have not caught up to the v1.2 spec fix. The lesson generalizes — an API's contract is only as reliable as the data layer beneath it.

Abstraction thickness matters too. [Conductor](/reading/2026-04/2026-04-30t231709-conductor) wraps QuickBooks Desktop's qbXML/SOAP surface in a fully-typed REST and SDK layer, trading a brittle protocol-level interface for a stable, versioned one. [Your Agent Loves MCP](/reading/2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis) makes the inverse point: MCP adds an abstraction layer suited to human-navigable tooling, but agents that can call raw APIs directly pay unnecessary token costs for that indirection.

Finally, API shape affects how well automated tools — including LLMs — can reason about a codebase. Both [AI Likes Deep Modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) and [The Vertical Codebase](/reading/2026-07/2026-07-04t141323-the-vertical-codebase) note that narrow, cohesive interfaces are easier for AI agents to navigate than sprawling ones, reinforcing that good API design is not just a human-ergonomics concern.
