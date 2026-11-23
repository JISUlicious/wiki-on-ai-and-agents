---
title: "GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance"
type: source
created: 2026-11-23
updated: 2026-11-23
sources:
  - guard-regret-guided-recursive-self-improvement-zhang-2026.md
arxiv_id: "2611.23476"
year: 2026
authors:
  - Minghe Zhang
  - Xuetao Kang
  - Yifei Ming
  - Yanfei Chen
  - Han Yu
  - Yufan Zhuang
  - Chen-Yu Lee
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance

**Minghe Zhang, Xuetao Kang** (equal contribution), **Yifei Ming, Yanfei Chen, Han Yu, Yufan Zhuang, Chen-Yu Lee** ([[google|Google]] Cloud) — [arXiv:2611.23476](https://arxiv.org/abs/2611.23476), cs.AI, 17 Nov 2026.

## Summary

[[recursive-self-improvement|RSI]] of a persistent agent harness (prompts, skills, tool rules, memory) around a frozen model often backfires without external graders. Reflection and scalar scores mix two signals: behaviors the last edit *newly broke* and gaps that were *never solved*. The paper names three failure modes: local overfitting (over-triggering rules), catastrophic forgetting, and memory pollution.

**GUARD** (Grader-free UED with Adaptive Rule Distillation) runs a four-step loop per round:
1. **Self-review.** Before execution, compile the task prompt and tool schema into atomic binary checks. Grade each trajectory with a two-layer reviewer (sandbox execution + semantic trace).
2. **Analyze.** Rank criteria by paired directional regret (Δhurt + Δgap), putting fresh regressions ahead of old gaps. Pin rules that stay satisfied.
3. **Propose.** Sample M ≥ 2 candidate playbooks in parallel and rank them by critic-free, group-standardized fitness ([[grpo|GRPO]]-inspired; selection, not gradients). Contrast best and worst to rewrite proposal prompts.
4. **Gate (Soft-HURT).** Promote only if gains exceed regressions. Narrow over-triggering rules with `[iff <condition>]` preconditions instead of deleting them. Log rejected edits.

At test time pooling, review, and gating are off: one frozen harness, one pass (pass@1).

## Key points

- **Theory.** Dense checklist grading removes a 1/ε discovery penalty on rare invariants (Thm 2). Paired priority ranks every fresh regression above non-regressed criteria (Prop 1). Gating keeps self-review scores non-decreasing on the gated buffer (Thm 1).
- **EvoHarnessBench hosted (Gemini 4, 43 test tasks).** 80.80% ACC vs. 71.91% no-evolve (+8.89pp, p=0.008) and 74.52% Meta-Harness (p=0.11). Solved 25/43. Only arm with no negative BWT/FWT. Tokens per task 59,651 vs. 131,032 (−54.5%); 0/43 step-budget exhaustions vs. 6–10 for baselines; playbook 2,315 chars vs. 4,538–10,013.
- **Drift Gauntlet (4 hidden-drift streams, Gemini 4).** Final mean 73.22% vs. 69.92% base (+3.30pp) and 72.40% for [[gepa|GEPA]]. **0/12 block drops** and 0.00pp post-block forgetting. Baselines show 3–8 drops; RRSI ends below base (67.92%).
- **PAST-Bench (12 memory families).** Leads update (0.924), mechanism (0.878), write precision (0.776), and evolve (0.436), at the 0.167 pollution floor. RRSI and Meta-Harness reach 0.500 pollution.
- **Gate fidelity.** 19/19 execution-gated promotions are non-regressive on held-out. A one-layer (LLM-only) reviewer passes 22.2% of execution-broken traces; two-layer passes 0%.
- **Ablation.** Parallel two-candidate pooling beats sequential single-candidate search (+2.23pp, p=0.027) and cuts rejected gate rounds by 64%.
- **Setups.** Single-model Gemini 4 for all roles on the main suites. A cross-model setup pairs a gemini-3.8-flash solver with a [[claude-opus-5-5]] reviewer/distiller.

## Concepts & entities

- [[recursive-self-improvement]], [[self-improving-agent]] — the setting.
- [[agentic-harness-engineering]] — the harness as a non-parametric policy.
- [[continual-learning]] — forgetting and transfer metrics (BWT, FWT, plasticity, stability).
- [[grpo]] — inspiration for group-relative candidate scoring.
- [[gepa]], [[meta-harness-lee-2026]], [[rrsi-regularized-recursive-self-improvement-agent-harnesses-xia-2026]] — baselines, plus Hermes+ (the PAST-Bench memory agent, Xue et al.) and MemToolAgent.
- [[on-the-fragility-of-self-improving-agents-ye-2026]] — related work on self-edits degrading agents.
- [[memory-evolution]], [[procedural-memory]] — playbook rules and SOP updates.
- [[mcp]] — EvoHarnessBench evolving tools.
- [[claude-opus-5-5]], [[google]].

## References

- [arXiv:2611.23476](https://arxiv.org/abs/2611.23476)
- Benchmarks: PAST-Bench, EvoHarnessBench (EnterpriseOps-Gym), Drift Gauntlet, legal/financial suites.
- UED curriculum regret (PAIRED line) and GRPO.
