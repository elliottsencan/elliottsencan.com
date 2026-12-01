---
title: Benchmarks
summary: >-
  Benchmarks measure AI and software system performance, but sources across MAS,
  LLM inference, and code generation consistently show that benchmark numbers
  mislead when tests are mismatched to the system being evaluated.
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
compiled_at: '2026-12-01T08:23:57.609Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6938
    output_tokens: 1212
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
  cost_usd: 0.038994
---
A benchmark is only as useful as its fit to the thing being measured. That principle appears repeatedly across sources here, in contexts ranging from multi-agent coordination to LLM reasoning effort to Rust image processing.

The clearest statement of the problem comes from [Meiklejohn's part 7](/reading/2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7) of his MAS series: HumanEval, SWE-bench, and similar tests were designed for single agents and cannot measure coordination quality, communication overhead, or failure recovery. When researchers report MAS results on these tests, the numbers describe how well individual agents write code, not how well the system handles the properties that make multi-agent architectures distinct. The vocabulary series [part 2](/reading/2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the) names this gap explicitly: Chen et al.'s challenge levels expose missing benchmarks as one of the field's structural holes.

The empirical picture from [wave 2 papers](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2) (MAST, MAS-FIRE, Silo-Bench) partially fills that gap, measuring production failure rates of 41-87% rather than task-completion scores on clean benchmarks. These numbers are more informative but harder to compare across systems because they measure different topologies and failure modes.

SysMoBench [tackles a different mismatch](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla): LLMs score near-perfect on TLA+ syntax but only ~46% on conformance and ~41% on invariant correctness when asked to model real system implementations. High scores on the syntax benchmark are practically meaningless because the useful question is whether the model captures actual system behavior, not whether it produces valid grammar.

A hands-on [Opus 4.7 benchmark](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning) on 29 real GraphQL tasks found a non-monotonic curve across reasoning-effort levels: medium effort outperformed high, xhigh, and max on pass rate, equivalence, and cost-efficiency. The result is a reminder that benchmark design choices (task type, success criteria, cost accounting) determine what gets optimized, not just what gets measured.

Capability benchmarks for LLMs over time tell their own story. [Woodruff et al.](/reading/2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier) find that frontier models' no-CoT task-completion time horizons have roughly doubled each year since 2019, with GPT-5.5 handling ~3-minute human tasks at 50% reliability. That framing converts abstract capability scores into a more interpretable unit.

Similar skepticism applies outside AI. [The token-compression critique](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) of RTK points out that its 60-90% token savings are computed on Bash output stripping, not on task-accuracy, making the headline metric a vanity number that tells nothing about whether the tool helps agents succeed. [Imbue's SWE-bench Pro experiment](/reading/2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse) demonstrates that an AI review pipeline can degrade correct code even while improving aggregate benchmark scores, because regressions on already-passing cases are averaged away.

[The performance-gains post](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter) makes the complementary point at the system level: even order-of-magnitude speedups on a benchmark can fail to change outcomes if the bottleneck is upstream attention thresholds, discrete capacity increments, or pipeline backpressure. Benchmark gains that do not map to the actual constraint are real but irrelevant.

The [AI memory systems comparison](/reading/2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison) includes benchmarks as one filterable axis across 74 systems, treating coverage and comparability as open variables rather than settled ground. The honest version of a benchmark, across all these sources, is one that specifies what it cannot measure at least as clearly as what it can.
