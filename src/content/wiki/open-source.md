---
title: Open source
summary: >-
  Open source spans from foundational infrastructure and security risks to
  community governance and licensing tensions, covering the full lifecycle of
  publicly available code — from release to deprecation to contested
  stewardship.
sources:
  - 2026-04/2026-04-24t093356-unsloth
  - >-
    2026-04/2026-04-29t172018-how-to-build-scalable-web-apps-with-openais-privacy-filter
  - 2026-04/2026-04-29t173553-canitrun-can-my-gpu-run-this-llm
  - >-
    2026-04/2026-04-30t231634-supply-chain-attack-using-invisible-code-hits-github-and
  - 2026-05/2026-05-02t094735-approaching-zero-bugs
  - 2026-05/2026-05-03t105219-radar-open-source-kubernetes-ui
  - 2026-05/2026-05-03t105238-radar-or-the-missing-open-source-kubernetes-ui
  - 2026-05/2026-05-03t173422-vectorize-iohindsight
  - 2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama
  - 2026-05/2026-05-05t071908-oobaboogatextgen
  - 2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt
  - 2026-05/2026-05-10t205349-github-is-sinking
  - 2026-05/2026-05-10t213609-raiyanyahyahow-to-train-your-gpt
  - >-
    2026-05/2026-05-12t165232-seven-cool-javascript-libraries-you-should-know-about
  - >-
    2026-05/2026-05-12t215147-running-claude-code-with-a-local-model-via-lm-studio
  - 2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs
  - 2026-05/2026-05-14t222554-piyush-mishra-00helply
  - >-
    2026-05/2026-05-27t181744-ruby-vs-java-vs-typescript-my-experience-on-building-a
  - 2026-05/2026-05-31t164554-jj-vcsjj
  - >-
    2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store
  - 2026-06/2026-06-17t075738-gunnargray-devunicode-animations
  - 2026-06/2026-06-17t075816-matt-palmer
  - 2026-06/2026-06-23t231556-if-i-could-make-my-own-github
  - 2026-07/2026-07-02t052125-jangles-bytepythia
  - 2026-07/2026-07-03t044356-project-gutenberg-document-33283
  - 2026-07/2026-07-09t070315-the-submarine
  - >-
    2026-07/2026-07-14t210058-your-app-could-have-been-a-webpage-so-i-fixed-it-for-you
  - 2026-07/2026-07-20t215754-stop-using-opencode
  - 2026-08/2026-08-10t220951-gvzdvclaudish-to-english
  - >-
    2026-08/2026-08-29t130644-reducing-zods-memory-footprint-by-an-order-of-magnitude
compiled_at: '2026-12-01T08:33:03.071Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 10904
    output_tokens: 1306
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
  cost_usd: 0.052302
---
Open source is both a licensing posture and a social contract. Code released under licenses like MIT or Apache 2.0 grants users the right to inspect, modify, and redistribute, but the actual meaning of that grant depends on how maintainers behave over time, what dependencies they pull in, and whether the project's governance holds when commercial pressures arrive.

The infrastructure tier is well represented here. [Jujutsu](/reading/2026-05/2026-05-31t164554-jj-vcsjj) is a Git-compatible VCS with a novel working-copy model, released openly. [Radar](/reading/2026-05/2026-05-03t105238-radar-or-the-missing-open-source-kubernetes-ui) ships as a single Apache 2.0 binary that consolidates Kubernetes topology, Helm, GitOps, and security audits without requiring a cloud account. [Unsloth](/reading/2026-04/2026-04-24t093356-unsloth) offers fine-tuning tooling for LLMs with custom CUDA kernels, claiming up to 30x faster training and 90% lower memory than FlashAttention 2. [oobabooga/text-generation-webui](/reading/2026-05/2026-05-05t071908-oobaboogatextgen) provides a fully local, offline-capable inference frontend with an OpenAI-compatible API. [vectorize-io/hindsight](/reading/2026-05/2026-05-03t173422-vectorize-iohindsight) is an open-source agent memory system designed to give LLM agents biomimetic memory structures that persist beyond conversation history. Each of these is unambiguously open and self-hostable.

Beyond tooling, open source is a substrate for learning. [raiyanyahya/how-to-train-your-gpt](/reading/2026-05/2026-05-06t173338-raiyanyahyahow-to-train-your-gpt) is a 12-chapter annotated walkthrough for building a decoder-only LLM from scratch, released as a public repository. gunnargray-dev/unicode-animations is a zero-dependency npm package offering 18 braille spinner animations, MIT-licensed, with no cloud calls and no bundled dependencies. [Arthur Pastel's optimization of image-rs fast\_blur](/reading/2026-05/2026-05-14t151252-5-faster-fastblur-in-image-rs) demonstrates the open-source contribution loop: a Rust library's public source code made targeted optimization possible, and the result feeds back upstream.

Governance and trust are recurring tensions. [The "Friends Don't Let Friends Use Ollama" post](/reading/2026-05/2026-05-05t071447-friends-dont-let-friends-use-ollama) documents a canonical open-source cautionary arc: a project gains adoption on the strength of an open, local-first promise, then obscures its core dependency (llama.cpp), ships inferior inference performance, and pivots toward a closed-source GUI and VC-backed cloud product. The critique argues the original social contract was broken. The [Stop Using OpenCode post](/reading/2026-07/2026-07-20t215754-stop-using-opencode) raises a different governance failure: an open-source AI coding agent that is insecure by default, connecting a remote LLM to a local shell with minimal configuration gatekeeping.

Security is an underappreciated open-source liability. The [invisible Unicode supply-chain attack](/reading/2026-04/2026-04-30t231634-supply-chain-attack-using-invisible-code-hits-github-and) describes 151 malicious npm and GitHub packages that encoded payloads in invisible Unicode variation-selector characters, bypassing code review and static analysis entirely while remaining executable at runtime. Open registries and forges are the attack surface, and the openness that enables inspection does not guarantee inspection happens.

The forge layer itself is under scrutiny. [David Bushell's piece on GitHub](/reading/2026-05/2026-05-10t205349-github-is-sinking) argues the platform has degraded under Microsoft and recommends migrating to Codeberg, Forgejo, or self-hosted Git. [Mat Duggan's wishlist](/reading/2026-06/2026-06-23t231556-if-i-could-make-my-own-github) goes further, describing the features a reimagined open forge would need: pre-commit remote CI, stacked PRs as first-class objects, signed and offline-usable Actions, and a smaller self-hostable unit than GitHub Enterprise.

Finally, [Daniel Stenberg's analysis of curl](/reading/2026-05/2026-05-02t094735-approaching-zero-bugs) uses vulnerability age and bugfix-rate data to argue that even a well-maintained, decades-old open-source project shows no measurable convergence toward zero latent bugs, despite new AI-assisted static analysis tools. Open source does not automatically produce quality; it provides the conditions under which quality can be pursued, criticized, and improved over time.
