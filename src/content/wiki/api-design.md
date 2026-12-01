---
title: API design
summary: >-
  Good API design minimizes surface area, enforces correct shapes at boundaries,
  and hides implementation complexity behind stable interfaces, a principle that
  runs from module structure to schema validation to component contracts.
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
compiled_at: '2026-12-01T08:23:06.820Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 8208
    output_tokens: 852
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
  cost_usd: 0.037404
---
The most consistent thread across sources on API design is the value of a small, stable surface hiding as much as possible. [Go Monk's analysis of deep modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules) makes this explicit: a narrow interface over a large implementation reduces the cognitive load on callers, and that benefit applies equally to human readers and LLM-assisted coding. Shallow modules, where the interface is roughly as large as the implementation, offer no abstraction at all.

The same logic shows up at the component level. [Kobi Hari's critique of bloated Angular components](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to) argues that dozens of inputs constitute a wide, fragile API; the fix is the Composite Components pattern, decomposing concerns into directives and sub-components so each piece exposes only what it must.

At the data boundary between client and server, schema validation becomes the enforcement mechanism for a contract that the API surface implies but rarely guarantees. [Daniel Sogl's Zod-with-RxJS approach in Angular](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) catches unexpected response shapes at development time rather than letting them propagate as runtime errors. Zod itself appears as a recommended tool in [a broader JS library survey](/reading/2026-05/2026-05-12t165232-seven-cool-javascript-libraries-you-should-know-about) for the same reason: it makes the expected shape of data explicit and checkable. [Zod 4.5's memory optimization work](/reading/2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude) shows the library investing in its own internal API quality, using lazily memoizing prototype getters to cut heap usage by an order of magnitude without changing the public interface.

Abstraction layers over legacy protocols illustrate the same principle at a larger scale. [Conductor](/reading/2026-04/2026-04-30t231709-conductor) wraps QuickBooks Desktop's qbXML and SOAP protocol behind a fully-typed Python, Node.js, and REST API, letting developers interact with 130+ object types without touching the underlying wire format.

Data format design feeds into API reliability in subtler ways. [The YAML Norway problem](/reading/2026-05/2026-05-18t113714-yaml-thats-norway-problem) is a case where a configuration format's implicit type coercion rules turned a country code into a boolean, a parsing contract that violated caller expectations silently. Explicit typing, as Zod enforces, is the direct answer to this class of problem.

Finally, [Ajeesh Mohan's argument about MCP versus direct APIs for agents](/reading/2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis) reframes the deep-module principle for AI consumers: a GUI-like abstraction layer is appropriate for humans but wastes tokens and limits composability when the caller is an agent capable of using a lower-level API directly. The right surface area depends on who is calling.
