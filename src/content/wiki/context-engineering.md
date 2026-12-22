---
title: Context engineering
summary: >-
  Context engineering is the discipline of deliberately constructing,
  compressing, persisting, and retrieving what an LLM sees in its context window
  — treating that window as the primary lever for agent quality, cost, and
  reliability.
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
compiled_at: '2026-12-22T00:07:56.121Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 9112
    output_tokens: 1283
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
  cost_usd: 0.046581
---
Context engineering treats the context window not as a passive container but as the central engineering surface of any LLM-based system. Where early prompt engineering focused on crafting individual instructions, context engineering is concerned with what information reaches the model, in what form, at what cost, and how it persists across turns and sessions.

The clearest statement of this comes from [12-factor-agents factor 5](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents), which argues that execution state and business state should both be derived from the context window thread rather than maintained separately. When the context window is the single source of truth, serialization, debugging, recovery, and forking all become trivial consequences of that design choice. The [harness engineering course](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) formalizes this further, naming five subsystems — instructions, state, verification, scope, and session lifecycle — that together determine whether a model produces dependable output.

Persisting context across sessions is a recurring problem. [Storybloq](/reading/2026-05/2026-05-11t155625-storybloqstorybloq) addresses it with a `.story/` directory of JSON files that carry coding session history forward, while [Anthropic's long-running agent harness](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) uses an initializer agent that writes a progress file so a downstream coding agent can resume coherently across many context windows. The [LostWarrior knowledge-base CLI](/reading/2026-04/2026-04-30t232126-lostwarriorknowledge-base) organizes project context as tiered Markdown with a machine-readable manifest so agents can navigate without burning excess tokens.

What goes into the window is as important as what stays out. [headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs and RAG chunks before they reach the model, claiming 60–95% token reduction. KV caching, described in [Everpure's inference cost piece](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching), treats the cached attention state as a persistent data asset that can reduce prefill costs by up to 20x. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) takes a different angle, applying wavelet transforms to source code to produce multi-resolution structural views that are more token-efficient than raw file contents. A skeptical counterpoint from [Mroczek](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) notes that compression tools without task-accuracy benchmarks can produce misleading savings metrics while silently degrading pipeline reliability.

Retrieval strategy is part of context engineering too. [PageIndex](/reading/2026-05/2026-05-06t171355-vectifyaipageindex) replaces vector similarity with LLM reasoning over hierarchical document trees, achieving high accuracy on financial benchmarks without embeddings. [Karpathy's LLM wiki pattern](/reading/2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways) takes the opposite extreme: ingest documents into structured Markdown files that can be queried wholesale, trading RAG's retrieval overhead for cross-document synthesis — but at the cost of hallucinations baked in at ingest, making lint checks non-negotiable.

Memory architecture sits adjacent to context engineering. [The belief-maintenance framing](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage) argues that systems fail when they store bare assertions without provenance, confidence, or revision history; the fix is tracking beliefs as structured records with supersession and outcome scoring. [zerostack's plain-file approach](/reading/2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store) shows that for constrained environments, regex search over Markdown can outperform vector stores on practical grounds.

At the organizational level, [The Typical Set](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code) argues that context engineering is not purely a technical problem: shared context, specification clarity, and management coherence are the real constraints, and agents amplify whatever alignment or misalignment already exists. [harness-forge](/reading/2026-06/2026-06-14t091145-001tmfharness-forge) formalizes the optimization side of this, running propose-score-Pareto loops over memory, retrieval, context construction, and prompt templates to improve the scaffolding around a fixed model.
