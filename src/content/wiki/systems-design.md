---
title: Systems design
summary: >-
  Systems design spans the tradeoffs and structural decisions that determine how
  software behaves at scale — from network protocol defaults and distributed
  state to component boundaries and the diagrams engineers use to reason about
  all of it.
sources:
  - >-
    2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work
  - 2026-04/2026-04-30t231027-munificentcraftinginterpreters
  - 2026-04/2026-04-30t231511-temporal
  - 2026-05/2026-05-01t112302-the-three-durable-function-forms
  - >-
    2026-05/2026-05-04t231858-how-container-filesystem-works-building-a-docker-like
  - 2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs
  - 2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle
  - 2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams
  - 2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown
  - 2026-06/2026-06-13t081411-signals-the-push-pull-based-algorithm
  - 2026-06/2026-06-21t231758-nasa-technical-report-20070005136
  - 2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time
compiled_at: '2026-12-01T08:36:16.948Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4144
    output_tokens: 806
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
  cost_usd: 0.024522
---
Systems design is less a single discipline than a cluster of concerns that surface whenever a codebase grows past what any one person can hold in their head. The sources here span several of those concerns, and taken together they sketch a consistent theme: good design is about managing tradeoffs clearly, not applying rules mechanically.

At the network layer, [Marc Brooker's case for TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) illustrates how a default chosen for one era's hardware becomes a silent latency tax in another. The Nagle/delayed-ACK interaction is a canonical example of two individually-reasonable design decisions composing badly at the system boundary.

Distributed state introduces a harder class of problems. [Temporal's durable execution model](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so applications can recover from failure without manual reconciliation logic. [Jack Vanlightly's taxonomy of durable function forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps this space further, distinguishing stateless functions, sessions, and actors along a behavior-state continuum and showing how platforms like Temporal and Restate implement each pattern differently.

Component boundary decisions appear at a smaller scale too. [Henrique Teixeira's reading of the Single Responsibility Principle](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle) argues that the common interpretation, "do one thing," produces over-granularized classes that increase cognitive load rather than reducing it. The actual principle is about cohesive grouping under a single accountable responsibility.

Communicating structure is its own challenge. [Billy Pilger's catalogue of architecture diagram mistakes](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams) covers pitfalls like unlabeled resources, fan traps, and diagrams that collapse runtime behavior into a single static view, each of which obscures the very tradeoffs a diagram is supposed to surface.

Performance tradeoffs show up at multiple levels. [Linear's architecture](/reading/2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown) achieves near-instant UI through local-first IndexedDB sync and optimistic updates. [The image-rs blur optimization](/reading/2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs) achieves a 5.9x speedup by replacing float arithmetic with integer accumulators, a reminder that algorithmic choices inside a component boundary carry system-level consequences.

[Fagner Brack's critique of algorithm interviews](/reading/2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work) ties this together: production engineering requires reading tradeoffs and shipping incrementally against messy real-world inputs, which is what systems design actually demands.
