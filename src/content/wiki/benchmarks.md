---
title: Benchmarks
summary: >-
  Benchmarks measure system performance, but across AI and software engineering
  they repeatedly expose the same gap: a metric optimized for one context
  misleads when applied to another, and impressive numbers often fail to
  translate into real-world outcomes.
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
compiled_at: '2026-12-22T00:07:21.509Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6938
    output_tokens: 1149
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
  cost_usd: 0.038049
---
A benchmark is only as useful as the gap between what it measures and what actually matters in production. That gap recurs across nearly every domain covered by the sources here.

In multi-agent LLM systems, the gap is structural. Meiklejohn argues that HumanEval, SWE-bench, and similar tests were built for single-agent evaluation and cannot capture coordination quality, communication overhead, or failure recovery [Getting Up to Speed on Multi-Agent Systems, Part 7](/reading/2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7). The 2025 empirical papers he surveys in Wave 2 — MAST, MAS-FIRE, and Silo-Bench — do measure production failure rates and find them between 41% and 87%, but those numbers describe breakdown modes, not the coordination taxonomy the field still lacks [Getting Up to Speed on Multi-Agent Systems, Part 4](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2). The vocabulary piece in the same series notes that challenge-level frameworks from Chen et al. expose outright gaps — unevolved agents, missing benchmarks — rather than fill them [Getting Up to Speed on Multi-Agent Systems, Part 2](/reading/2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the).

SysMoBench illustrates a different version of the same problem. LLMs score near-perfect on TLA+ syntax but only around 46% on conformance and 41% on invariants when asked to model real system code [Can LLMs model real-world systems in TLA+?](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla). Syntax correctness is the easy part; fidelity to actual implementations is what a formal-methods benchmark needs to measure, and it doesn't.

The token-compression tool RTK offers a pointed example of a vanity metric. Its claimed 60–90% token savings measure only Bash output stripping, with no task-accuracy benchmark to show the compression doesn't degrade downstream agent behavior [The Token Compression Illusion](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk). Similarly, the SWE-bench Pro pipeline study at Imbue found that an AI reviewer-fixer loop broke correct code — measuring pass rate without tracking regressions produces a misleading signal about net quality [How AI Code Review Can Make Correct Code Worse](/reading/2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse).

Even genuine performance gains can be meaningless in context. Colin Breck's analysis of attention thresholds, discrete capacity increments, and pipeline backpressure explains why order-of-magnitude speedups often change nothing in production [When Impressive Performance Gains Do Not Matter](/reading/2026-06/2026-06-30t185207-when-impressive-performance-gains-do-not-matter). The 20x KV cache inference speedup from Pure Storage is a real number, but whether it matters depends entirely on whether inference latency is the actual bottleneck [20x Faster Inference with the First KV Cache for S3 and NFS](/reading/2026-05/2026-05-20t073157-20x-faster-inference-with-the-first-kv-cache-for-s3-and-nfs).

The hands-on Claude Opus 4.7 reasoning-curve study shows the problem at the model level: more reasoning budget does not monotonically improve pass rate, and medium effort beats high, xhigh, and max on both quality and cost across 29 real tasks [Opus 4.7 Low vs Medium vs High vs Xhigh vs Max](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning). The benchmark that exposes this is task-specific and hand-assembled; standard leaderboard numbers wouldn't reveal it.

The consistent pattern: benchmarks designed for one unit of analysis (a single agent, a syntax checker, a throughput meter) produce numbers that look decisive and travel poorly to the system level where decisions actually get made.
