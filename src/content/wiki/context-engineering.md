---
title: Context engineering
summary: >-
  Context engineering is the practice of deliberately constructing, structuring,
  and managing what information enters an LLM's context window — covering
  retrieval strategy, state representation, compression, and persistence across
  agent sessions.
sources:
  - >-
    2026-04/2026-04-27t114138-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base
  - 2026-04/2026-04-30t232126-lostwarriorknowledge-base
  - 2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways
  - 2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code
  - 2026-05/2026-05-06t171355-vectifyaipageindex
  - 2026-05/2026-05-11t155625-storybloqstorybloq
  - 2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering
  - 2026-05/2026-05-18t222802-raellioctowiz
  - 2026-05/2026-05-19t174452-humanlayer12-factor-agents
  - 2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents
  - >-
    2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching
  - >-
    2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - 2026-06/2026-06-04t194244-inside-openais-in-house-data-agent
  - >-
    2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - 2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - >-
    2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store
  - >-
    2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage
  - 2026-06/2026-06-13t083401-sgupai-fable5md
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - 2026-06/2026-06-20t145835-chopratejasheadroom
  - 2026-06/2026-06-21t112220-agentic-engineering
  - >-
    2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk
  - >-
    2026-07/2026-07-23t215330-humanlayeradvanced-context-engineering-for-coding-agents
  - 2026-08/2026-08-29t224355-how-llms-actually-work
compiled_at: '2026-12-29T01:34:27.456Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 9112
    output_tokens: 1225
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
  cost_usd: 0.045711
---
Context engineering has emerged as a distinct discipline sitting between prompt writing and infrastructure design. Where prompt engineering concerns the wording of individual instructions, context engineering concerns the full pipeline of what information reaches the model, in what form, at what cost, and how that information is maintained across turns and sessions.

The clearest statement of the problem comes from [12-factor-agents factor 5](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents), which argues that execution state and business state should both be derived from the context window rather than maintained separately. The context window becomes the single source of truth: serializable, debuggable, forkable, and resumable. [Anthropic's long-running agent harness](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) operationalizes this by using an initializer agent to scaffold a progress file and git repo, then handing off to an incremental coding agent that reads that file at the start of each new context window to avoid re-deriving what it already knows.

Retrieval strategy is central to context quality. [PageIndex](/reading/2026-05/2026-05-06t171355-vectifyaipageindex) replaces vector similarity with LLM-driven hierarchical tree traversal, reaching 98.7% accuracy on FinanceBench by reasoning about document structure rather than embedding proximity. The Karpathy LLM-wiki pattern — described practically in [one Reddit thread](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) and stress-tested in [another](/reading/2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways) — compiles raw documents into curated Markdown at ingest time so the model can reason across the full corpus without retrieval at query time. The tradeoff: hallucinations baked in at ingest propagate structurally, making lint and health-check steps non-negotiable.

Compression is the other half of the problem. [headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs, logs, and RAG chunks before they reach the model, claiming 60–95% token reduction. The [agentic engineering reference](/reading/2026-06/2026-06-21t112220-agentic-engineering) names context rot — the degradation of reasoning quality as context windows fill with stale or low-signal content — as a first-class engineering concern. [Recursive Language Models](/reading/2026-06/2026-06-04t194033-the-potential-of-rlms) address this by keeping data in a REPL environment and letting the model pull selectively into token space, treating context as a managed view rather than an append-only log. Compression claims require scrutiny: [one critique of RTK](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) notes that headline token savings are often vanity metrics that strip only Bash output and lack task-accuracy benchmarks.

Memory systems are a subproblem. [zerostack's design](/reading/2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store) uses plain Markdown files with regex retrieval, trading sophistication for minimal RAM and provider neutrality. A sharper critique from [Jakedismo](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage) argues that most memory systems fail because they store assertions without provenance, confidence, or revision history — the problem is belief maintenance, not storage.

At the infrastructure layer, [KV caching](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) reframes the computed attention state as a persistent data asset, reducing prefill costs by up to 20x when cache hits are engineered deliberately. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) applies wavelet transforms to source code to produce multi-resolution structural views that give models precise context without language-specific parsers.

Organizationally, [The Typical Set](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code) argues that context quality is ultimately a human coordination problem: agents amplify whatever specification clarity and shared understanding already exist in a team. Good context engineering cannot substitute for organizational coherence.
