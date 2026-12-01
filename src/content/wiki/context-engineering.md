---
title: Context engineering
summary: >-
  Context engineering is the practice of deliberately shaping what information
  enters an LLM's context window, covering retrieval, compression, state
  management, and memory design to make AI systems accurate and cost-efficient.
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
compiled_at: '2026-12-01T08:24:35.314Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 9112
    output_tokens: 1524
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
  cost_usd: 0.050196
---
The phrase "context engineering" names a discipline that sits beneath prompt engineering and above raw infrastructure: deciding precisely what goes into an LLM's context window, in what form, at what cost, and with what guarantees about accuracy. The sources here approach it from many angles, but the common thread is that model capability is rarely the binding constraint. What breaks systems is poorly curated, stale, bloated, or structurally unsound context.

The most direct statement of this comes from [The Typical Set](/reading/2026-05/2026-05-06t110728-the-bottleneck-was-never-the-code), which argues the real bottleneck in coding agents is organizational context — shared understanding, specification clarity, coherent requirements — not code generation itself. Agents amplify whatever alignment or misalignment already exists in the information they receive.

Retrieval is the first place context breaks down. Standard RAG, which uses vector similarity to fetch chunks, has a well-documented ceiling. [PageIndex](/reading/2026-05/2026-05-06t171355-vectifyaipageindex) replaces vector search with LLM-driven reasoning over hierarchical tree indexes, reaching 98.7% accuracy on FinanceBench. The Karpathy LLM-wiki pattern goes further, having the model pre-synthesize raw documents into structured Markdown so the full knowledge base fits in context without retrieval at all — [a Reddit walkthrough](/reading/2026-04/2026-04-30t232052-how-to-implement-karpathys-llm-knowledge-base) calls this superior to RAG for curated research. But [a practitioner building it end-to-end](/reading/2026-04/2026-04-30t232201-building-karpathys-llm-wiki-honest-takeaways) found that hallucinations baked in at ingest propagate structurally, making a lint step non-negotiable.

State management is the second failure mode. [12-factor-agents Factor 5](/reading/2026-05/2026-05-19t174452-humanlayer12-factor-agents) argues that execution state and business state should unify into a single context-window-derived thread, enabling serialization, recovery, and forking from any point. Anthropic's [long-running agent harness](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) instantiates this with an initializer that scaffolds a feature list and progress file across context windows. The [Storybloq CLI](/reading/2026-05/2026-05-11t155625-storybloqstorybloq) does the same for coding sessions with a .story/ directory of JSON files, while [LostWarrior's knowledge-base](/reading/2026-04/2026-04-30t232126-lostwarriorknowledge-base) organizes project context as tiered Markdown with both human-readable and machine-readable outputs.

Memory is a related but distinct sub-problem. [Jakedismo's belief-maintenance framing](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage) reframes storage as provenance: the question is not what to store but how to track confidence, scope, and revision history. The zerostack team reached a simpler conclusion — [plain Markdown files with regex retrieval](/reading/2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store) beat vector stores given constraints of minimal RAM and provider neutrality.

Compression is a third lever. [Headroom](/reading/2026-06/2026-06-20t145835-chopratejasheadroom) compresses tool outputs and RAG chunks before they reach the model, claiming 60-95% token reduction. [WaveScope](/reading/2026-06/2026-06-03t105229-putting-code-under-a-microscope-wavelet-based-context-for) applies Ricker wavelet transforms to source code, producing multi-resolution structural views without language-specific parsers. These sit alongside infrastructure-level approaches: [KV cache reuse](/reading/2026-05/2026-05-20t073125-how-to-cut-llm-inference-costs-with-kv-caching) can cut prefill costs by up to 20x by treating cached computation as a persistent shared asset. The skepticism matters here too: [Mroczek's critique of RTK](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) notes that compression tools reporting 60-90% savings often measure only stripped Bash output with no task-accuracy benchmarks.

Anthropics's analytics stack illustrates what carefully engineered context looks like in production: canonical datasets, a semantic layer, and curated skill docs [routed Claude to governed data sources](/reading/2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with) rather than free warehouse search, achieving 95% accuracy. A [critique from Genloop](/reading/2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got) notes that replicating those results requires months of senior data engineering that most organizations cannot sustain.

[Harness-forge](/reading/2026-06/2026-06-14t091145-001tmfharness-forge) formalizes context engineering as an optimization loop: a propose-score-Pareto cycle over memory layout, retrieval strategy, context construction, and prompt templates. The [harness engineering course](/reading/2026-05/2026-05-18t221205-walkinglabslearn-harness-engineering) structures this as five subsystems — instructions, state, verification, scope, and session lifecycle — that together convert unreliable model output into dependable results.
