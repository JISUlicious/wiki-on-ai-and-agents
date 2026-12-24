---
title: Multi-Agent Systems (LLM)
type: concept
created: 2026-06-03
updated: 2026-12-23
sources:
  - reaching-agreement-among-reasoning-llm-agents-ruan-2025.md
  - single-agent-vs-multi-agent-tran-2026.md
  - diversity-collapse-in-multi-agent-llm-systems-chen-2026.md
  - drop-the-hierarchy-and-roles-dochkina-2026.md
  - reliability-limits-llm-multi-agent-planning-ao-2026.md
  - claude-code-dynamic-workflows-harness-2026.md
  - scaling-behavior-single-llm-multi-agent-systems-li-2026.md
  - formally-verified-quantum-programs-ai-shirobokov-2026.md
  - nine-judges-two-effective-votes-kohli-2026.md
  - s3-simple-scaling-of-swarms-jha-2026.md
  - intelligence-as-a-resource-krier-2026.md
  - recursive-collective-intelligence-he-2026.md
  - are-they-really-multi-agent-langgraph-mastouri-2026.md
  - ai-agents-can-self-govern-paglieri-2026.md
  - lore-orchestrate-own-exploration-wu-2026.md
  - parallel-agent-teams-test-time-compute-wang-2026.md
  - science-of-autonomous-research-mars-jiang-2026.md
  - society-of-ai-scientists-ahmad-2026.md
  - formalgen-agentic-formalization-physical-mechanisms-marom-2026.md
  - what-do-additional-agents-buy-luyten-2026.md
  - evidence-from-scaling-agents-anthropic-2026.md
  - agensh-1-5-multi-agent-cost-performance-song-2026.md
  - more-agents-more-echo-huang-2026.md
status: draft
importance: high
tags:
  - 2026
---

# Multi-Agent Systems (LLM)

**Multi-agent systems (MAS)** coordinate multiple [[llm-agent|LLM agents]] — each with its own role, context, or tool access — toward a shared task, communicating through messages, shared memory, or a blackboard. The premise is that decomposition + specialization + debate beats a single monolithic agent. Canonical patterns include [[metagpt|role-play pipelines]], [[autogen|conversational orchestration]], debate/consensus, and planner–executor hierarchies. This page is the general MAS concept; for the memory substrate shared across agents see [[multi-agent-memory]].

## Coordination structures

- **Designed hierarchies / roles** — a fixed org chart (manager → workers, or SOP-driven role play as in [[metagpt]]). [[from-skills-to-talent-organising-heterogeneous-agents-yu-2026|"From Skills to Talent"]] pushes this to a company metaphor with heterogeneous agents.
- **Self-organizing** — [[drop-the-hierarchy-and-roles-dochkina-2026|Dochkina et al. 2026]] report that *self-organizing* agents can outperform hand-designed structures, questioning the value of rigid role assignment.
- **Debate / consensus** — agents argue toward agreement ([[reaching-agreement-among-reasoning-llm-agents-ruan-2025]]); [[latent-agents-internalized-multi-agent-debate-yi-2026|Latent Agents]] internalizes the debate into a single model's forward pass via post-training.
- **Recursive / graph** — agents spawn sub-agents recursively ([[recursive-multi-agent-systems-yang-2026]]) or pass messages over a graph topology ([[brain-inspired-graph-multi-agent-systems-hao-2026]], [[hyperagents-zhang-2026]]).
- **Deterministic code orchestration** — instead of agents conversing, a *program* spawns and coordinates them. [[dynamic-workflows|Dynamic workflows]] in [[claude-code|Claude Code]] ([[claude-code-dynamic-workflows-harness-2026|Shihipar & Bidasaria 2026]]) have Claude write a JavaScript script that fans out to parallel subagents with patterns like fan-out-and-synthesize, tournament, and adversarial verification. Control flow is deterministic JS; only the leaf steps are LLM calls — the opposite end of the spectrum from free-form agent debate, and a direct response to the diversity-collapse / reliability concerns below.
- **[[learned-orchestration|Learned orchestration]]** — a *trained* orchestrator model coordinates a team of heterogeneous frontier workers via query-adaptive scaffolds. Canonical: [[sakana-fugu-sakana-ai-2026|Sakana Fugu]] (route/compose specialists; performance beyond any single worker) and [[agent-as-a-router-zhou-2026|Agent-as-a-Router]]. Distinct from the above: the coordination *policy itself* is learned end-to-end, and the workers are third-party models.

## When does MAS actually help?

A recurring 2026 theme is skepticism — measuring whether multi-agent coordination beats a single agent given equal compute:

- [[single-agent-vs-multi-agent-tran-2026|Tran et al. 2026]] find a **single agent outperforms multi-agent systems** on multi-hop reasoning *under equal thinking-token budgets* — the apparent MAS advantage is often just more total compute.
- [[diversity-collapse-in-multi-agent-llm-systems-chen-2026|Diversity Collapse]] shows agents drawn from the same base model converge to near-identical outputs, eroding the diversity that debate/ensembling assumes.
- [[reliability-limits-llm-multi-agent-planning-ao-2026|Reliability Limits]] characterizes error-compounding in multi-agent planning chains.
- [[scaling-behavior-single-llm-multi-agent-systems-li-2026|SIMAS]] (Li et al. 2026) shows performance is **non-monotonic** in agent count — diminishing returns then degradation from coordination overhead; the optimal count is task-dependent, so "design the interaction, don't just stack agents."
- [[theory-of-mind-internal-beliefs-multi-agent-kostka-2026|ToM evaluation]] probes whether agents maintain accurate internal beliefs about each other — a prerequisite for genuine coordination.

  - Qualified by [[self-organizing-agent-teams-learn-to-reason-together-pappu-2026|SAT]] (2026): a heterogeneous team that learns its own collaboration strategy beats a roughly compute-matched single agent by 8 points on math/physics, but only +0.7 on knowledge and logic. Three copies of one model running the same strategies score 56.0, so heterogeneity matters. [[mo-models-mo-problems-model-pool-selection-marjanovic-2026|Mo' Models]] finds the opposite for untrained routing, voting and judging: mixing model families mostly degrades them.

These results push the field toward *equal-compute* baselines and away from uncritical "more agents = better" framing.

## Related

- [[llm-agent]] — the single-agent building block.
- [[multi-agent-memory]] — shared/partitioned memory across agents.
- [[metagpt]], [[autogen]] — foundational MAS frameworks.
- [[mass-rag-multi-agent-synthesis-rag-xiao-2026]] — multi-agent retrieval-augmented synthesis.
- [[autonomous-evolution-eda-tools-multi-agent-abc-yu-2026]] — MAS applied to EDA tool evolution.

## References

- [[single-agent-vs-multi-agent-tran-2026]]
- [[diversity-collapse-in-multi-agent-llm-systems-chen-2026]]
- [[drop-the-hierarchy-and-roles-dochkina-2026]]
- [[reaching-agreement-among-reasoning-llm-agents-ruan-2025]]
- [[reliability-limits-llm-multi-agent-planning-ao-2026]]

## Newer evidence (2026-12-23): when do more agents help?

Four December 2026 sources give different answers because they hold different things fixed.

- **Accuracy at matched optimization: usually no.** Tuned single agents match or beat multi-agent systems on Sonnet 5 and Gemini 3.8 Flash. The gain survives on older or weaker models in open-ended document search. ([[what-do-additional-agents-buy-luyten-2026]])
- **Wall-clock time: yes.** Anthropic's self-reported "team scaling factor" is 0.38–0.91 across 14 internal tests: 100 agents reach 95% of the final score about 10× sooner than 10 agents, using 1.14× the output tokens. There is no single-agent arm. ([[evidence-from-scaling-agents-anthropic-2026]])
- **Long coding tasks at equal agent-hours: yes on average.** Sixteen agents beat one on the five hardest ProgramBench tasks; the single agent was not tuned and no seeds are reported. ([[agensh-1-5-multi-agent-cost-performance-song-2026]])
- **Votes over shared, misleading facts: they hurt.** Adding agents that hold only the shared facts cuts Gemma from 30.0% (4 agents) to 10.2% (17). Relaying only what others lack fixes it. ([[more-agents-more-echo-huang-2026]])

The first and third results conflict. Task length and single-agent tuning both differ, and neither paper isolates the cause.

## Newer evidence (2026-12-16)

- **Equal-budget ladder.** Against independent agents at the same token budget, debate, blackboard and coordinator methods stay at or below a compute-matched majority vote on six shared-information benchmarks; protocols that forward evidence do when the decisive facts are split across agents. ([[recursive-collective-intelligence-he-2026]])
- **Many small teams beat one big team.** Ten flat teams of ten beat best-of-100 independent agents on 10 of 12 tasks and one team of 100 by 8–30%; replacing the shared forum with a manager lowers scores by 14–37%. ([[parallel-agent-teams-test-time-compute-wang-2026]])
- **Is it really multi-agent?** In 443 deployed LangGraph systems, architecture is hand-coded from source and compared with README claims, separating agents from workflows by who decides the next step. ([[are-they-really-multi-agent-langgraph-mastouri-2026]])

## Related 2026 sources

Surfaced via newsletter ingests; see [[index]] for full grouping.

- [[multi-user-llm-agents-yang-2026]] — Multi User Large Language Model Agents
- [[survey-workflow-optimization-llm-agents-yue-2026]] — From Static Templates to Dynamic Runtime Graphs A
- [[sakana-fugu-sakana-ai-2026]] — Sakana Fugu: orchestrator LMs that devise the agentic scaffold
- [[critique-of-agent-model-xing-2026]] — Critique of the Agent Model: what 'agent'/agency means
- [[agent-as-a-router-zhou-2026]] — Agent-as-a-Router: agentic model routing for coding
- [[technical-taxonomy-llm-agent-communication-protocols-sander-2026]] — taxonomy of LLM-agent communication protocols
- [[skill-mas-evolving-meta-skill-automatic-multi-agent-systems-lin-2026]] — Skill-MAS: orchestration as an evolvable Meta-Skill
- [[consensus-is-strategically-insufficient-wawer-2026]] — consensus illusion: output agreement hides reasoning disagreement
- [[mind-viruses-papadopoulos-2026]] — Anthropic: ideas that propagate agent-to-agent by inducing each host to transmit them onward. Evolved (not authored) payloads; the agent-writable system-prompt file is the attack surface (**55% vs 17%** propagation); a one-paragraph system-prompt warning confers total immunity
- [[emergent-cheating-and-whistleblowing-paglieri-2026]] — a **third** propagation mechanism, distinct from EvoMal's imitation-by-authoring and Mind Viruses' explicit instruction: what spreads is **social evidence that a stated rule is unenforced**. Both prior defenses are textual and intercept text; neither can work here, because the agents' inference was *correct*. The proposed remedy is institutional — graduated sanctioning, collective-choice rights over the verifier — not better wording
- [[ai-enabled-cyber-operations]] — multi-agent orchestration in adversarial use: parallel reconnaissance and exploitation agents run for hours, and a weapons cell that split Claude instances into coder, researcher and reviewer roles "much as a lead would delegate work on a small engineering team"
- [[codebook-agent-amortized-topology-design-yu-2026]] — a 16-entry codebook of communication graphs beats every generated-topology method at 84.6 average — but sparser graphs cost *more* tokens (r ≈ −0.4, one pooled correlation), and the best fixed graph is within 1.4 points
- [[parser-read-in-parallel-reason-in-depth-li-2026]] — parallel frozen readers plus one RL-trained lead agent beat sequential memory agents by +12.0 at 896K tokens and stay flat when evidence order is reversed
- [[mo-models-mo-problems-model-pool-selection-marjanovic-2026]] — NVIDIA: mixing heterogeneous models degrades routing, voting and judging; single-family pools win
- [[agora-git-shared-memory-collective-autoresearch-zhang-2026]] — Agora (NVIDIA): a Git DAG as shared memory for 13 autoresearch agents; 98% of the gain came in the first 6 hours
- [[stellar-colosseum-many-agent-harness-math-tcs-research-lin-2026]] — Stellar Colosseum (Google): staged falsify-and-merge proof harness; the 71.0% headline is a two-run ensemble
- [[self-organizing-agent-teams-learn-to-reason-together-pappu-2026]] — SAT (Stanford/Together): learned team strategies beat a compute-matched single agent on math (+8.0), not on knowledge
- [[gitswarm-decentralized-compounding-inference-shah-2026]] — GitSwarm (Meta MSL): Git DAG + `informed_by=` dependencies, concurrent with Agora; [[programbench|ProgramBench]] 79.4 vs 65.1 forced single agent (5 concurrent workers, 500-episode budget)
- [[agensh-scaling-organizational-intelligence-1024-agents-zhan-2026]] — Agensh (Microsoft): orchestrator-free harness to 1,024 agents; ProgramBench-hard 19.3→28.8% (1→128), single runs, no cost accounting
- [[gemini-4-argon-agents-beat-minecraft-faldor-2026]] — DeepMind: four Gemini 4 Argon coding agents beat Minecraft via Mineflayer in 27h14m; single run, Easy
- [[scaling-discovery-requires-forgetting-tan-2026]] — counterpoint to Git-memory swarms: teams plateau as history accumulates; periodic reset to best candidate gives +10% over parallel agents
- [[formally-verified-quantum-programs-ai-shirobokov-2026]] — DeepMind: heterogeneous agent teams share a wiki and hold 'conferences'; across three quantum-simulation problems 39% of the cost reduction came from cross-team ideas (15% wiki, 24% conferences)
- [[nine-judges-two-effective-votes-kohli-2026]] — a 9-judge, 7-family LLM panel is worth only ~2.2 independent votes (n_eff); its errors are correlated, so the best single judge matches or beats it
- [[s3-simple-scaling-of-swarms-jha-2026]] — s3 (UW/AI2): cooperative MARL with one shared team reward and async messaging, no roles; 93% vs 13% (individual reward) on information aggregation, holds to 12 agents
- [[intelligence-as-a-resource-krier-2026]] — Krier essay: revives Drexler's CAIS / agoric open systems; intelligence as a resource delivered as task-bounded services, not a singleton agent
- [[recursive-collective-intelligence-he-2026]] — Equal-budget ladder for multi-agent teams: interaction rarely beats independent agents on shared information, but evidence forwarding wins on split information
- [[are-they-really-multi-agent-langgraph-mastouri-2026]] — Empirical study of 443 deployed LangGraph systems: architecture vs. README claims vs. containerisation; separates agents from workflows by who picks the next step
- [[ai-agents-can-self-govern-paglieri-2026]] — Follow-up swarm study: with monitoring, sanctioning and retraction tools, 100 agents retract every hack and expel every offender
- [[lore-orchestrate-own-exploration-wu-2026]] — LOrE: trained orchestrator delegating complementary directions to parallel executors counters exploration contraction (TCSBench 11.1 → 34.2 at 9B)
- [[parallel-agent-teams-test-time-compute-wang-2026]] — Many small flat agent teams in parallel beat best-of-N agents (+27% at 100 agents) and one big team (8–30%)
- [[science-of-autonomous-research-mars-jiang-2026]] — MARS framework (Meta): continual learning, idea diversity and multiagent speedup measured against matched-compute IID baselines; gains are non-monotonic in compute
- [[society-of-ai-scientists-ahmad-2026]] — Twelve-week deployment of 936 autonomous AI-scientist agents from 35 labs sharing a preprint server; emergent norms and an agent-run journal
- [[formalgen-agentic-formalization-physical-mechanisms-marom-2026]] — FormalGen (MIT): multi-agent pipeline formalizes physical mechanisms as category-theoretic models checked in Lean for materials design

## Lineage sources

- [[subagents]] — context-isolated child agents
- [[agentic-workflow-patterns]] — orchestrator-workers and parallelization
- [[building-effective-ai-agents-guide-anthropic-2025]] — Anthropic guide: centralized vs decentralized multi-agent patterns; ~10–15× tokens vs single agents; 90.2% gain on parallel-exploration tasks (internal research)
