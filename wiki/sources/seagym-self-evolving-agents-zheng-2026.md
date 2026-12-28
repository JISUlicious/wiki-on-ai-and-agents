---
title: "SEAGym: An Evaluation Environment for Self-Evolving LLM Agents"
type: source
created: 2026-12-16
updated: 2026-12-28
sources:
  - seagym-self-evolving-agents-zheng-2026.md
arxiv_id: "2606.17546"
year: 2026
authors:
  - Congjie Zheng
  - Chuanyi Xue
  - Bin Liang
  - Jun Yang
  - Changshui Zhang
tags:
  - 2026
status: complete
importance: medium
---

# SEAGym: An Evaluation Environment for Self-Evolving LLM Agents

**Congjie Zheng, Chuanyi Xue, Bin Liang, Jun Yang, Changshui Zhang** ([[tsinghua-university|Tsinghua University]]) — [arXiv:2606.17546](https://arxiv.org/abs/2606.17546), cs.AI, 16 Jun 2026.

## Summary

The paper defines a **self-evolving agent** as one that uses task experience to update its persistent *harness* state (prompts, memory, tools, middleware, runtime configuration) and reuses that state on later tasks. Most agent benchmarks reset state between episodes. Lifelong benchmarks report a single sequential curve. Neither shows whether an update generalizes, overfits recent tasks, raises cost, or breaks older behavior.

**SEAGym** is an RL-style evaluation environment. The method under test supplies both the task policy and the harness-update rule. The environment controls task sampling, feedback, update schedules and snapshot assessment. Built on the Harbor container framework, it turns existing benchmarks into self-evolution task sources with:
- train batches and a frozen update-validation view;
- held-out in-distribution (ID) and out-of-distribution (OOD) transfer views;
- train-replay diagnostics for fixes and forgetting;
- saved snapshots plus token-cost records.

Schedule parameters (state reset, task reuse, batch size, update timing) cover single-task adaptation, online transfer and epoch-based batch learning.

## Key points

- **Instantiation.** 80 train tasks from Terminal-Bench 2.0 and text-only HLE Math/Physics, 35 validation and 55 ID test tasks, and 80 HLE CS/AI and Engineering OOD tasks. Five epochs with batch size 20. Three methods are compared on DeepSeek-V4-Flash:
  - **AHE**, [[agentic-harness-engineering|agentic harness engineering]]: rewrites prompts, tool constraints, middleware and runtime behavior;
  - **ACE**, [[agentic-context-engineering|agentic context engineering]]: maintains a skillbook or playbook;
  - **TF-GRPO**, training-free [[grpo|GRPO]]: uses grouped-rollout experience.
- **Results (best-validation snapshot).** AHE is the only method that improves all three views: validation 40.0 → 57.1, ID 40.0 → 49.1, OOD 22.5 → 28.8. ACE makes modest gains (+2.9 / +3.6 / +2.5). TF-GRPO matches AHE on validation (+17.1) but adds only +3.6 on ID, drops 2.5 points on OOD, and has the highest rollout cost (2.33M tokens per task). **Validation gain alone is not evidence of transferable improvement.**
- **Non-monotonic evolution.** AHE's final agent solves 43/80 train-replay tasks vs. 34/80 initially. After epoch 4, though, it collapsed to 6/80 because of an evolved message-construction regression in the middleware, then recovered in the final epoch. Relative to the start it fixed 13 tasks and forgot 4. A plain before/after comparison would hide this regression.
- **Batch size is non-monotonic.** Batch 20 gives +17.1 validation; batches 10 and 80 regress by about 14–17 points. Each update costs about 3–4M tokens regardless of batch size. Small batches mean many high-variance updates; large ones dilute the analysis per task and invite broad, brittle middleware edits.
- **Source diversity.** An HLE-only run reaches a useful intermediate snapshot, then collapses to 0% on all views. The mixed Terminal-Bench + HLE run also passes through a bad state but recovers, because the two sources expose different failure types (tool and environment vs. reasoning).
- **Cross-model transfer is asymmetric.** Same-backend ID gains range from +3.6 to +9.1. A DeepSeek-evolved harness gives +7.3 on GLM but −3.6 on GPT-5.4. A GPT-5.4-evolved harness gives +5.5 ID on GPT-5.4 but −7.5 on its OOD view. Harness updates fit the failure surface of the backend that produced them.
- **Limitations.** Only harness- and state-level evolution on two benchmark sources is covered; weight updates, multi-agent collaboration and continuous online streams are left for future work.

## Concepts & entities

- [[harness-evolution]] — an evaluation environment for harness-updating agents.
- [[self-improving-agent]] — the class of systems evaluated.
- [[agentic-harness-engineering]] — AHE; the harness as the object of evolution.
- [[agentic-context-engineering]] — ACE baseline.
- [[grpo]] — TF-GRPO baseline.
- [[continual-learning]] — forgetting and retention diagnostics carried over to agent-system learning.
- [[agent-evaluation]], [[agent-benchmark]], [[terminal-bench]] — evaluation protocol and task source.
- [[tsinghua-university]] — affiliation.
- [[benchmark]] — index of the benchmarks covered in this wiki.

## References

- [arXiv:2606.17546](https://arxiv.org/abs/2606.17546)
- Zhang et al., *ACE* (2026); Cai et al., *Training-Free GRPO* (2025); Lin et al., *AHE* (2026).
- Merrill et al., *Terminal-Bench 2.0* (2026); Phan et al., *Humanity's Last Exam* (2025); Jiang et al., *SEA-Eval* (2026).
