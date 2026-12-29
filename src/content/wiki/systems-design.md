---
title: Systems design
summary: >-
  Systems design spans the tradeoffs and structures that determine how software
  handles scale, failure, and complexity — from distributed workflow patterns to
  container internals, networking defaults, and the cognitive load imposed by
  architectural decisions.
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
compiled_at: '2026-12-29T01:45:56.609Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4144
    output_tokens: 709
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
  cost_usd: 0.023067
---
The core challenge in systems design is not choosing the right primitive but understanding the tradeoffs a choice creates downstream. [Marc Brooker's analysis of TCP_NODELAY](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) illustrates this precisely: Nagle's algorithm made sense when network packets were expensive, but its interaction with delayed ACKs now silently adds latency in datacenter environments where application-layer protocols have already solved the tiny-packet problem. The "right" default changed when the context changed.

Similar reasoning applies at higher abstraction levels. [Jack Vanlightly's taxonomy of durable execution](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) maps distributed workflow patterns onto a behavior-state continuum: stateless functions, sessions, and actors. Each form carries different assumptions about state persistence and failure recovery. [Temporal's durable execution model](/reading/2026-04/2026-04-30t231511-temporal) persists workflow state at every step so applications recover from failures without manual reconciliation, which is a systems-level commitment with real consequences for observability and operational complexity.

Container isolation follows the same logic of intentional constraint. [Ivan Velichko's walkthrough of building a Docker-like container from scratch](/reading/2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs) using Linux's unshare, mount, and pivot_root shows that the filesystem boundary is not magic but a deliberate layering of kernel namespaces and mount propagation rules.

At the module level, [Henrique Teixeira's reading of the Single Responsibility Principle](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle) argues that over-granularizing components violates the cognitive simplicity SRP is meant to provide. Responsibility is about cohesion under a single accountable concern, not minimizing line count per file.

Communicating these decisions is itself a systems problem. [Billy Pilger's critique of architecture diagrams](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams) identifies failure modes like unlabeled resources, fan traps, and overloaded master diagrams that obscure rather than clarify structure. And [Fagner Brack's argument](/reading/2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work) that production engineering requires reading tradeoffs and shipping incrementally reinforces that systems design is an ongoing practice of judgment, not a one-time architectural choice.
