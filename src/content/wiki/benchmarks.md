---
title: Benchmarks
summary: >-
  Benchmarks measure AI and software system performance, but the sources
  collectively show that benchmark design choices often obscure the gaps that
  matter most in practice — coordination quality, real-task reliability, and
  production constraints.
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
compiled_at: '2026-12-08T06:02:46.828Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 6938
    output_tokens: 1098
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
  cost_usd: 0.037284
---
A benchmark is only as useful as what it actually measures. Across AI and software engineering, the sources here repeatedly show a gap between what a benchmark reports and what matters in production.

In multi-agent LLM research, that gap is structural. [Meiklejohn's seventh installment](/reading/2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7) argues that HumanEval, SWE-bench, and similar tests were built for single agents and cannot measure coordination quality, communication overhead, or failure recovery. Using them to evaluate multi-agent systems produces numbers that look meaningful but describe something different from what practitioners care about. The [vocabulary post in the same series](/reading/2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the) surfaces missing benchmarks as a named gap in MAS taxonomy: Chen et al.'s challenge-level framework reveals what current tests leave unexamined.

Even benchmarks that exist can mislead. Wave 2 MAS research — MAST, MAS-FIRE, and Silo-Bench, surveyed by [Meiklejohn](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2) — found failure rates of 41–87% in production, but those numbers only became visible once researchers built evaluations targeting inter-agent reasoning rather than task completion alone. SysMoBench takes a similar approach for LLM formal verification: [Cheng et al.](/reading/2026-05/2026-05-08t175639-can-llms-model-real-world-systems-in-tla) found near-perfect syntax scores on TLA+ generation alongside only ~46% conformance and ~41% invariant accuracy, revealing that surface fluency masks inability to faithfully model actual implementations.

The same problem appears in narrower settings. [Mroczek](/reading/2026-06/2026-06-22t165934-the-token-compression-illusion-why-im-skeptical-of-rtk) argues that RTK's claimed 60–90% token savings are vanity metrics because they measure compression rate rather than task accuracy — a benchmark omission that obscures real reliability trade-offs. [Imbue's SWE-bench Pro experiment](/reading/2026-06/2026-06-23t212958-how-ai-code-review-can-make-correct-code-worse) surfaces another wrinkle: aggregate pass rates can hide regression behavior, where a pipeline improves on some tasks while silently breaking correct code on others.

Benchmarks also interact with reasoning effort in non-obvious ways. [A hands-on evaluation of Claude Opus 4.7](/reading/2026-05/2026-05-14t190300-opus-47-low-vs-medium-vs-high-vs-xhigh-vs-max-the-reasoning) across five effort levels on 29 real GraphQL tasks found a non-monotonic curve: medium effort outperformed high, xhigh, and max on pass rate, equivalence, and cost — a result that only appears when the benchmark uses real tasks with varied structure rather than uniform difficulty.

Capability benchmarks for frontier models face a different challenge: temporal drift. [Woodruff et al.](/reading/2026-06/2026-06-10t221112-estimating-no-cot-task-completion-time-horizons-of-frontier) measure no-chain-of-thought task completion and find GPT-5.5 handles roughly three-minute human tasks at 50% reliability, with capability doubling roughly yearly since 2019. That framing — time-horizon rather than accuracy percentage — is an attempt to make benchmark results legible across model generations.

The design of benchmarks shapes research incentives as much as it reflects them. [Meiklejohn's open questions post](/reading/2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open) notes that the MAS field is quietly rediscovering distributed systems problems — topology, failure recovery, backpressure — without the vocabulary to name them, partly because existing benchmarks never required measuring those properties. What you can't benchmark, you don't optimize.
