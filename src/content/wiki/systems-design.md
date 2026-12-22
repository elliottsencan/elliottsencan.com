---
title: Systems design
summary: >-
  Systems design spans the tradeoffs and structural decisions that determine how
  software behaves at scale, from network protocol defaults and filesystem
  internals to workflow durability, reactivity models, and the communication of
  architecture through diagrams.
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
compiled_at: '2026-12-22T00:19:48.517Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 4144
    output_tokens: 956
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
  cost_usd: 0.026772
---
Systems design is less a discipline than a continuous negotiation between competing constraints: latency, reliability, complexity, and cognitive load. The sources here cut across several layers of that negotiation.

At the network layer, [Marc Brooker's case against Nagle's algorithm](/reading/2026-07/2026-07-19t073255-its-always-tcpnodelay-every-damn-time) illustrates how a default chosen for 1980s modem links silently degrades latency in modern datacenters, because the interaction between Nagle and delayed ACK creates stalls that application-layer protocols have long since rendered unnecessary. Knowing when a system assumption has expired is core to good design.

At the infrastructure layer, [Temporal's durable execution model](/reading/2026-04/2026-04-30t231511-temporal) and [Jack Vanlightly's taxonomy of durable function forms](/reading/2026-05/2026-05-01t112302-the-three-durable-function-forms) show how reliability guarantees are encoded in platform architecture. Vanlightly maps stateless functions, sessions, and actors along a behavior-state continuum, then compares how Temporal, Restate, DBOS, and Resonate each implement those patterns. Choosing among them is a systems design decision with long-term consequences for failure recovery and state management.

Container isolation is another example of layered design decisions made concrete. [Ivan Velichko's walkthrough of building a Docker-like container from scratch](/reading/2026-05/2026-05-04t231858-how-container-filesystem-works-building-a-docker-like) shows how mount namespaces, mount propagation, and pivot_root compose into filesystem isolation, making visible what normally sits beneath an abstraction boundary.

Performance architecture has its own design vocabulary. [Linear's near-instant UI](/reading/2026-06/2026-06-11t111011-hows-linear-so-fast-a-technical-breakdown) is a product of local-first IndexedDB sync, optimistic updates, service worker precaching, and aggressive code splitting. Each choice is a tradeoff: consistency for responsiveness, network round trips for local state. [The image-rs blur optimization](/reading/2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs) is a narrower but structurally similar story, where replacing float arithmetic with integer accumulators and division with reciprocal multiplication produces a 5.9x speedup.

At the design communication layer, [the Ilograph piece on architecture diagram mistakes](/reading/2026-06/2026-06-11t083730-7-more-common-mistakes-in-architecture-diagrams) argues that unlabeled resources, overloaded master diagrams, and oversimplified behavioral flows are not just aesthetic problems. They obscure the actual system structure and produce shared misunderstanding rather than shared understanding.

Module and responsibility boundaries are a recurring design question. [The Single Responsibility Principle article](/reading/2026-06/2026-06-04t073318-single-responsibility-the-distorted-principle) argues that SRP is misread as "do one thing" when it means cohesive grouping under a single accountable responsibility. Over-granularizing produces the complexity it was meant to prevent.

[Fagner Brack's piece on algorithm interviews](/reading/2026-04/2026-04-30t155134-learn-algorithms-for-interviews-forget-them-for-work) makes the broader point that production engineering requires reading tradeoffs and shipping incrementally under real-world constraints, skills orthogonal to whiteboard algorithm performance. That framing applies directly to systems design: the discipline is not about optimal solutions to bounded problems but about navigating unbounded, messy ones.
