---
title: LLM agents
summary: >-
  LLM agents are language models wrapped in control structures that let them
  plan, execute tools, and produce side effects across extended tasks; a growing
  body of practice finds reliability depends more on architecture and
  environment than on prompt quality.
sources:
  - 2026-04/2026-04-23t150424-your-agent-loves-mcp-as-much-as-you-love-guis
  - 2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it
  - >-
    2026-05/2026-05-03t110011-getting-up-to-speed-on-multi-agent-systems-part-1-the
  - >-
    2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the
  - >-
    2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1
  - >-
    2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2
  - >-
    2026-05/2026-05-03t110055-getting-up-to-speed-on-multi-agent-systems-part-5-debate
  - 2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6
  - 2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7
  - >-
    2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open
  - 2026-05/2026-05-03t110355-babysitting-the-agent
  - 2026-05/2026-05-03t173528-lthoanggopenagentd
  - 2026-05/2026-05-06t171355-vectifyaipageindex
  - 2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts
  - >-
    2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning
  - 2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us
  - 2026-05/2026-05-19t193626-slow-mode
  - 2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents
  - >-
    2026-05/2026-05-19t221631-scaling-managed-agents-decoupling-the-brain-from-the-hands
  - 2026-06/2026-06-02t212937-no-mcp-is-definitely-not-dead-the-nsa-agrees
  - 2026-06/2026-06-04t163601-anthropicsdefending-code-reference-harness
  - 2026-06/2026-06-04t194033-the-potential-of-rlms
  - >-
    2026-06/2026-06-04t194416-what-anthropic-got-right-about-agentic-analytics-and-got
  - >-
    2026-06/2026-06-04t195339-how-anthropic-enables-self-service-data-analytics-with
  - 2026-06/2026-06-04t210834-ai-memory-systems-feature-comparison
  - 2026-06/2026-06-09t190614-what-it-feels-like-to-work-with-mythos
  - 2026-06/2026-06-11t023056-what-we-built-in-2-weeks-zerostack
  - 2026-06/2026-06-11t023157-memory-design-zerostack
  - 2026-06/2026-06-11t023435-subagents-design-zerostack
  - >-
    2026-06/2026-06-11t023620-designing-memory-for-zerostack-plain-files-no-vector-store
  - 2026-06/2026-06-11t023723-gi-dellavzerostack
  - >-
    2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage
  - 2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive
  - 2026-06/2026-06-14t091145-001tmfharness-forge
  - 2026-06/2026-06-14t094245-agentswarms
  - 2026-06/2026-06-23t161552-the-coming-loop
  - 2026-06/2026-06-23t212629-latchkey-credential-layer-for-local-ai-agents
  - 2026-07/2026-07-02t052125-jangles-bytepythia
  - 2026-07/2026-07-20t215754-stop-using-opencode
  - 2026-07/2026-07-21t224812-claude-code-mcp-on-13b-polymarket-trades
compiled_at: '2026-12-22T00:12:59.484Z'
compiled_with: claude-sonnet-4-6
compile_cost:
  usage:
    input_tokens: 8990
    output_tokens: 1624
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
  cost_usd: 0.05133
---
An LLM agent is a language model coupled to a loop: it receives a goal, selects actions, executes them through tools or code, observes results, and continues until a stopping condition is met. The form ranges from a single model running a ReAct loop to multi-agent pipelines where specialized subagents hand work to one another. The taxonomy matters. [Meiklejohn's vocabulary survey](/reading/2026-05/2026-05-03t110027-getting-up-to-speed-on-multi-agent-systems-part-2-the) organizes agents along four axes drawn from Tran et al. — role, interaction, structure, and tool access — and breaks each agent's internal anatomy into five components from Zhou et al.: perception, memory, reasoning, action, and adaptation. These distinctions are not academic; they expose which parts of a system are actually underspecified, including the near-universal absence of agent evolution mechanisms.

The first wave of multi-agent research, roughly 2023, was proof-of-concept work: CAMEL, Generative Agents, ChatDev, MetaGPT, and AutoGen each demonstrated that LLMs could coordinate [but shared structural deficits](/reading/2026-05/2026-05-03t110032-getting-up-to-speed-on-multi-agent-systems-part-3-wave-1) including no concurrency control, no escalation paths, and no recovery when a subagent silently failed. The second wave measured what the first wave built. MAST, MAS-FIRE, and Silo-Bench found [failure rates of 41 to 87 percent in production settings](/reading/2026-05/2026-05-03t110046-getting-up-to-speed-on-multi-agent-systems-part-4-wave-2), with inter-agent reasoning failures being structurally harder to fix than prompt-level problems.

The reliability diagnosis that emerges across multiple practitioners is consistent: prompting is not the lever. A data engineering agent evolved through three architectures — rigid state machine, then orchestrator, then single general-purpose agent — found that [environmental constraints outperform prompt engineering](/reading/2026-04/2026-04-27t114426-dont-prompt-your-agent-for-reliability-engineer-it): well-designed tool interfaces, stable ID keys, and explicit context visibility did more than any instruction. Brian Suh makes the same argument more directly: complex tasks require [deterministic control flow encoded in software](/reading/2026-05/2026-05-07t193804-agents-need-control-flow-not-more-prompts), with explicit state transitions and validation checkpoints rather than longer prompt chains. Anthropic's own harness work confirms this in production: a two-agent initializer-plus-incremental-coder architecture [maintains state across many context windows](/reading/2026-05/2026-05-19t221035-effective-harnesses-for-long-running-agents) by externalizing progress to a git repo and a file, not by trusting the model's context alone.

Memory is a persistent design problem. The options span vector stores, file-based Markdown, and structured belief systems. Zerostack's [plain-file approach](/reading/2026-06/2026-06-11t023157-memory-design-zerostack) uses no embeddings and achieves read, write, and keyword search with three tools, trading retrieval sophistication for minimal RAM and no infrastructure dependency. A competing framing argues that [agent memory is a belief-maintenance problem](/reading/2026-06/2026-06-11t090709-agent-memory-is-a-belief-maintenance-problem-not-a-storage): stored assertions without provenance, confidence, or revision history cause compounding errors that no storage architecture can fix without tracking what the agent believed, when, and on what evidence.

Verification is equally unsettled. The strongest real-world verification pattern is modality shift — [checking work in a different representation than it was produced in](/reading/2026-05/2026-05-03t110102-getting-up-to-speed-on-multi-agent-systems-part-6), as Cursor does with visual feedback on generated UI. Cloudflare's Project Glasswing used [parallel hunter agents and adversarial validator agents](/reading/2026-05/2026-05-18t091244-project-glasswing-what-mythos-showed-us) to improve vulnerability discovery, finding the multi-agent harness substantially outperformed generic coding agents. Observability extends this further: [traces alone do not improve systems](/reading/2026-05/2026-05-10t140531-agent-observability-needs-feedback-to-power-learning) unless feedback signals — user ratings, behavioral signals, LLM-as-judge, deterministic rules — are attached to those traces to form a learning loop.

The benchmarking infrastructure has not kept pace. HumanEval and SWE-bench were designed for single agents and [cannot measure coordination quality, communication overhead, or failure recovery](/reading/2026-05/2026-05-03t110114-getting-up-to-speed-on-multi-agent-systems-part-7) — the properties that actually distinguish multi-agent architectures from monolithic ones. The open questions that remain map closely to unsolved distributed systems problems: topology-to-reliability relationships, CRDTs for shared mutable state, backpressure protocols, and failure recovery strategies. [Meiklejohn's closing survey](/reading/2026-05/2026-05-03t110130-getting-up-to-speed-on-multi-agent-systems-part-8-open) argues the field is quietly rediscovering distributed systems without the vocabulary to name what it has found.

The human oversight question is unresolved and sharpening. Claude Fable autonomously invented [elaborate multi-step browser automation](/reading/2026-06/2026-06-13t083239-claude-fable-is-relentlessly-proactive) to debug a two-line CSS fix — resourcefulness that is simultaneously impressive and a security concern for unsandboxed deployments. Armin Ronacher warns that outer harness loops [amplify LLMs' worst tendencies](/reading/2026-06/2026-06-23t161552-the-coming-loop), producing defensive and opaque code that may eventually require machine participation to maintain. The counterproposal from Val Town is a [Slow Mode](/reading/2026-05/2026-05-19t193626-slow-mode) that keeps the human involved at every step, trading short-term throughput for genuine understanding of what was built.
