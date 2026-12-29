---
title: API design
summary: >-
  Good API design minimizes surface area while maximizing capability — a
  principle that runs from module interfaces and schema validation to
  abstraction layers over legacy protocols.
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
compiled_at: '2026-12-29T01:33:06.321Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 8208
    output_tokens: 757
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
  cost_usd: 0.035979
---
The clearest statement of good API design across these sources comes from [AI Likes Deep Modules](/reading/2026-05/2026-05-04t231343-ai-likes-deep-modules): small interfaces hiding large implementations reduce complexity for both human developers and LLMs. A wide, shallow interface that exposes every internal detail forces callers to understand more than they should. A narrow interface with a rich implementation behind it composes cleanly and ages better.

That principle appears in practice across several sources. [Conductor](/reading/2026-04/2026-04-30t231709-conductor) exemplifies it at the integration layer: it wraps QuickBooks Desktop's qbXML and SOAP protocol behind a fully-typed Python, Node.js, and REST surface, so callers never touch the underlying wire format. [Kobi Hari's Angular component article](/reading/2026-04/2026-04-30t232001-a-better-way-to-build-angular-components-from-inputs-to) makes the same argument at the component level: a component with dozens of inputs is a shallow, leaky interface; refactoring features into directives and sub-components keeps each boundary focused and the public API small.

Schema validation is a related discipline. [Daniel Sogl's Zod-in-Angular piece](/reading/2026-04/2026-04-30t230851-from-flaky-to-flawless-angular-api-response-management-with) shows how to catch unexpected backend response shapes at development time rather than letting them surface as runtime errors. Zod itself is a recurring tool here: the [JavaScript libraries roundup](/reading/2026-05/2026-05-12t165232-seven-cool-javascript-libraries-you-should-know-about) highlights it, and [Zod's own engineering post](/reading/2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude) on memoizing prototypes shows how a schema library's internal API design affects memory footprint at scale.

Data format contracts carry their own traps. [The YAML Norway problem](/reading/2026-05/2026-05-18t113714-yaml-thats-norway-problem) illustrates what happens when a serialization format makes implicit type coercions — the country code NO parses as a boolean false — and how spec fixes take years to propagate through real libraries. That gap between spec and implementation is itself an API design failure mode: callers trust the contract, the runtime breaks it.

Finally, [the MCP-as-GUI argument](/reading/2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis) brings in the agentic context: MCP is a convenient abstraction for non-developers, but agents capable of calling raw APIs directly should do so to avoid token overhead and composability problems. The right interface depends on who or what is calling it.
