---
title: Context engineering
summary: >-
  Context engineering is the practice of deliberately shaping what information
  enters an LLM's context window, when, and in what form — emerging as the
  central discipline behind reliable agent behavior.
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
compiled_at: '2026-12-08T06:03:20.932Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 9112
    output_tokens: 1363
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
  cost_usd: 0.047781
---
The phrase "context engineering" names something practitioners have been doing implicitly for years but are now treating as a first-class engineering problem: deciding what goes into the token window, how it is structured, and how it survives across sessions. The sources collected here converge on a shared claim: model capability is rarely the binding constraint. What breaks agents is context — too much, too little, stale, or unstructured.

The most direct statement comes from [humanlayer/12-factor-agents](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents), which argues that execution state and business state should be unified into a single context-window-derived thread. The benefits follow from that simplicity: trivial serialization, easier debugging, and the ability to resume or fork any agent run by replaying a stored thread. That framing makes context the source of truth, not a side-channel.

Anthropics engineering posts show what that looks like at scale. [Effective Harnesses for Long-Running Agents](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) describes a two-agent pattern where an initializer writes a progress file that subsequent agents read, letting Claude maintain coherent intent across context windows without recomputing state from scratch. [Scaling Managed Agents](/reading/2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands) separates the session log, harness, and sandbox into stable interfaces, cutting p50 time-to-first-token by roughly 60% — in part by making the context layer independently cacheable and swappable.

That caching angle is taken further by [KV caching](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching), which argues that treating the KV cache as a persistent shared asset — reloaded via fast storage rather than recomputed — can reduce prefill costs by up to 20x. Context engineering and inference cost are the same problem seen from different sides.

What goes into the window matters as much as how it is managed. [Anthropic's self-service analytics stack](/reading/2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with) achieved 95% accuracy on internal queries not through a smarter model but through canonical datasets, a semantic layer, and curated skill documents that route queries to governed sources. [OpenAI's internal data agent](/reading/2026-06/2026-06-04t194244-inside-openais-in-house-data-agent) stacks schema metadata, human annotations, code enrichment, institutional docs, and self-improving memory into layered context. Both treat context construction as a data engineering problem.

The Karpathy LLM-wiki pattern — documented in [honest builder takeaways](/reading/2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways) and a [practical implementation guide](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) — applies similar logic to research corpora: compile documents into structured Markdown so the model can reason across them without RAG. The tradeoff is that hallucinations baked in at ingest propagate structurally, making lint and verification non-negotiable.

Token budgets drive multiple structural choices. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) uses wavelet transforms to give LLMs multi-resolution code views without language-specific parsers, compressing structure into fewer tokens. [Headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs and RAG chunks before they reach the model, claiming 60-95% reduction. A skeptical counterpoint from [token compression criticism](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) notes that compression claims are often vanity metrics if unaccompanied by task-accuracy benchmarks.

Memory systems are a subproblem of context engineering. [zerostack's file-based approach](/reading/2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store) favors plain Markdown and regex retrieval over vector stores, prioritizing low infrastructure overhead. [The belief-maintenance framing](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage) goes further, arguing that most memory systems fail because they store bare assertions without provenance or confidence scores, letting contradictory or outdated beliefs persist silently in context.

The organizational dimension surfaces in [The bottleneck was never the code](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code), which observes that coding agents amplify whatever alignment or misalignment already exists in a team. Specification clarity and shared context are organizational products; the agent harness cannot manufacture them. Context engineering, at that level, is as much about who maintains the knowledge as how it is formatted.
