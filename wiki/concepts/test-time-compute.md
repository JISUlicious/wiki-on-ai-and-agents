---
title: Test-Time Compute
type: concept
created: 2026-06-19
updated: 2026-12-23
sources:
  - sleep-time-compute-lin-2025.md
  - timetravelcontainer-live-forking-sandbox-guo-2026.md
  - lore-orchestrate-own-exploration-wu-2026.md
  - last-mile-of-retrieval-survey-zhao-2026.md
  - parallel-agent-teams-test-time-compute-wang-2026.md
  - learning-from-recurrence-looped-lm-chen-2026.md
  - science-of-autonomous-research-mars-jiang-2026.md
  - video-models-are-in-context-learners-hochlehnert-2026.md
  - what-do-additional-agents-buy-luyten-2026.md
status: draft
importance: high
tags:
  - 2026
---

# Test-Time Compute

Test-time compute is the strategy of spending more inference-time computation — through longer reasoning, search over candidates, or drawing multiple samples — to raise accuracy on hard problems. Rather than relying solely on a larger model, the system trades extra compute at answer time for better results. It builds on [[chain-of-thought]] and motivates ideas like [[sleep-time-compute]].

## References

- [[sleep-time-compute-lin-2025]]

## Newer evidence (2026-12-16)

- **Exploration contraction.** The share of a long CoT spent on new directions falls from 58% to under 5%; a trained orchestrator that delegates complementary directions to parallel executors lifts TCSBench from 11.1 to 34.2 at 9B and keeps gaining past 1M tokens. ([[lore-orchestrate-own-exploration-wu-2026]])
- **Parallel teams.** At 100 agents, ten flat teams of ten score 27% higher than best-of-100 independent agents on average; best-of-N reaches 60–94% of its 100-agent gain by 20 agents. ([[parallel-agent-teams-test-time-compute-wang-2026]])
- **Continual learning vs. IID sampling** in autoresearch is non-monotonic in compute: IID wins at the smallest budgets and the gap peaks at intermediate compute, so a single-budget comparison can point either way. ([[science-of-autonomous-research-mars-jiang-2026]])

## Related 2026 sources

- [[ttpo-test-time-policy-optimization-wang-2026]] — transductive test-time *training*: LoRA adapters fitted over the unlabeled test set with **consensus as the reward** — no verifier, no execution. The paper never compares against self-consistency at matched compute, and its own Figure 6 shows the trained model rising to meet what untrained 12-sample voting already achieved
- [[thinking-with-looped-flows-suleymanzade-2026]] — Looped flows: train looped reasoners with flow-matching losses; ARC-AGI-1 58.8 pass@2 at 5–7M parameters
- [[using-claude-code-spending-your-effort-shihipar-2026]] — Shihipar: on Terminal-Bench 3.0, more effort buys verification and edge-case testing, not better approaches
- [[timetravelcontainer-live-forking-sandbox-guo-2026]] — TimeTravelContainer: gVisor-based rootless runtime that live-forks a running agent sandbox with copy-on-write for tree search and rollback
- [[lore-orchestrate-own-exploration-wu-2026]] — LOrE: trained orchestrator delegating complementary directions to parallel executors counters exploration contraction (TCSBench 11.1 → 34.2 at 9B)
- [[last-mile-of-retrieval-survey-zhao-2026]] — Survey ordering retrieval systems by how much of the post-search 'last mile' (reading, link-following, query refinement) the LLM takes over
- [[parallel-agent-teams-test-time-compute-wang-2026]] — Many small flat agent teams in parallel beat best-of-N agents (+27% at 100 agents) and one big team (8–30%)
- [[learning-from-recurrence-looped-lm-chen-2026]] — Looped OLMo-2-1B retrofit: extra recurrence mostly reshuffles already-top tokens; depth-induced preferences can be distilled back
- [[science-of-autonomous-research-mars-jiang-2026]] — MARS framework (Meta): continual learning, idea diversity and multiagent speedup measured against matched-compute IID baselines; gains are non-monotonic in compute
- [[video-models-are-in-context-learners-hochlehnert-2026]] — Video models (Gemini Omni 1.1, Seedance 2.5) use in-context input–output examples to lower error without weight updates: a 'GPT-3 moment'
- [[what-do-additional-agents-buy-luyten-2026]] — on the newest models, continuing in one compacting context roughly matches spending the same budget on extra agents.

## Lineage sources

- [[dual-process-theory]] — System 2 as extra inference compute
- [[dualformer-su-2024]] — one model with fast, slow and auto modes
- [[system-1x-saha-2024]] — a hybridization dial between fast and slow planning
