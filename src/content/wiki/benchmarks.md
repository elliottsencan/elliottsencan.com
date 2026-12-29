---
title: Benchmarks
summary: >-
  Benchmarks measure AI and software system performance, but sources across MAS
  research, LLM evaluation, and optimization work consistently show that
  benchmark numbers mislead when tests are misaligned with the actual behaviors
  that matter in production.
sources:
  - 2026-04/2026-04-29t171532-vision-language-models-better-faster-stronger
  - 2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm
  - >-
    2026-05/2026-05-03t103643-sycophantic-chatbots-cause-delusional-spiraling-even-in
  - >-
    2026-05/2026-05-03t110011-getting-up-to-speed-on-multi-agent-systems-part-1-the
  - >-
    2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the
  - >-
    2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1
  - >-
    2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2
  - 2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6
  - 2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7
  - >-
    2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open
  - >-
    2026-05/2026-05-03t115608-how-to-choose-between-single-and-multi-agent-solutions
  - 2026-05/2026-05-04t235011-plurai
  - 2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla
  - 2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs
  - >-
    2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning
  - >-
    2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs
  - 2026-05/2026-05-28t074225-welcome-robot-overlords-please-dont-fire-us
  - 2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison
  - >-
    2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - >-
    2026-06/2026-06-20t053342-if-llms-have-human-like-attributes-then-so-does-age-of
  - >-
    2026-06/2026-06-21t192506-arch-router-aligning-llm-routing-with-human-preferences
  - >-
    2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk
  - 2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse
  - 2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter
  - >-
    2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude
compiled_at: '2026-12-29T01:33:57.388Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6938
    output_tokens: 1122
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
  cost_usd: 0.037644
---
A benchmark is only as useful as its alignment with the thing being measured. That gap between what a test scores and what actually matters in production is a recurring problem across the sources here, from multi-agent coordination research to LLM inference optimization.

The most direct treatment appears in [Part 7 of Meiklejohn's MAS series](/reading/2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7), which argues that HumanEval, SWE-bench, and similar tests were built for single agents and cannot measure coordination quality, communication overhead, or failure recovery. These are exactly the properties that distinguish multi-agent systems from single-agent ones. When the [Wave 2 empirical papers](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2) report failure rates of 41-87% across MAST, MAS-FIRE, and Silo-Bench, those numbers emerge from benchmarks designed to surface production failures rather than paper over them. The [vocabulary piece](/reading/2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the) confirms that missing benchmarks show up as an explicit gap in Chen et al.'s challenge-level taxonomy.

The same misalignment problem appears in LLM formal verification. [SysMoBench](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla) tests leading LLMs on generating TLA+ specs from real system code and finds near-perfect syntax scores alongside only ~46% conformance and ~41% invariant scores. Models score well on the easy dimension and badly on the meaningful one, because syntax is easy to verify automatically and semantic faithfulness is not.

Benchmarks can also be gamed or misread at the presentation layer. [The RTK token-compression critique](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) calls out claimed 60-90% token savings as vanity metrics because the tool only strips Bash output and no task-accuracy benchmark supports the reliability trade-off. Similarly, the [Opus 4.7 reasoning-curve study](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning) finds a non-monotonic relationship between reasoning effort and pass rate on 29 real GraphQL tasks: medium effort wins on cost-efficiency while high, xhigh, and max spend more without improving quality. More compute does not monotonically improve benchmark outcomes.

Task-completion time horizons offer another angle. [Woodruff et al.](/reading/2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier) measure how well frontier LLMs complete tasks without chain-of-thought, finding GPT-5.5 handles roughly three-minute human tasks at 50% reliability, with capability doubling roughly annually since 2019. This benchmark design is explicit about what it is not measuring: CoT-assisted performance, which matters for safety monitoring.

Even when benchmarks are well-designed, [Colin Breck's performance-gains post](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter) is a useful corrective. Attention thresholds, discrete capacity increments, and pipeline backpressure can make order-of-magnitude benchmark improvements irrelevant to actual outcomes. A 5.9x speedup in [image-rs fast_blur](/reading/2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs) is a real and reproducible number; whether it changes anything downstream depends on where blur sits in the pipeline.

The [AI memory systems comparison table](/reading/2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison) includes benchmarks as one filterable axis across 74 systems, treating them as one signal among several rather than the primary ranking criterion. That framing reflects a reasonable empirical posture: benchmarks are inputs to judgment, not substitutes for it.
