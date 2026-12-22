---
title: API design
summary: >-
  Good API design minimizes surface area, enforces strong contracts at
  boundaries, and hides implementation complexity — principles that apply
  equally to library interfaces, component inputs, data schemas, and service
  wrappers.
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
compiled_at: '2026-12-22T00:06:27.899Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 8208
    output_tokens: 777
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
  cost_usd: 0.036279
---
The core tension in API design is between expressiveness and complexity. A wide interface that exposes every knob gives callers flexibility but raises cognitive load and maintenance burden. [Go Monk's argument for deep modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) makes this explicit: small interfaces hiding large implementations reduce the number of things a caller needs to understand, and that compression matters as much for LLMs reading code as for humans.

The same principle appears at the component level. [Kobi Hari on Angular components](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to) argues that a component with dozens of inputs is effectively a poorly designed API: each input is a contract obligation, and when unrelated concerns accumulate in one place, the interface grows brittle. Refactoring toward composite components and directives moves surface area down to smaller, coherent units.

Strong contracts at API boundaries are another recurring theme. [Daniel Sogl's Zod-in-Angular piece](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) treats runtime schema validation as a boundary enforcement mechanism: when a backend response arrives, validate its shape immediately so unexpected structures surface as dev-time errors rather than silent downstream failures. [Zod's own memory-footprint work](/reading/2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude) shows the library's internal API evolution, where memoizing prototype getters replace eagerly bound methods to cut heap allocation without changing the public contract.

Data format choices can undermine contracts even when schema tooling is correct. [The YAML Norway problem](/reading/2026-05/2026-05-18t113714-yaml-thats-norway-problem) illustrates how implicit type coercion in a serialization format causes values like `NO` to parse as `false`, a subtle contract violation that persists in popular parsers despite spec corrections. API designers choosing serialization formats carry the weight of those format semantics.

Abstraction layers over legacy systems are another application of these principles. [Conductor](/reading/2026-04/2026-04-30t231709-conductor) wraps QuickBooks Desktop's qbXML and SOAP interfaces behind a fully-typed REST and SDK surface, trading the complexity of an ancient protocol for a narrow, predictable interface that developers can actually reason about.

Finally, [Ajeesh Mohan's MCP piece](/reading/2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis) reframes the question for agentic contexts: when an AI agent is the caller, a high-level protocol like MCP adds token overhead and limits composability compared to direct API or scripting access. The right level of abstraction depends on who or what is consuming the interface.
