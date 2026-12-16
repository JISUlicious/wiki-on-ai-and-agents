---
title: "Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - who-verifies-the-verifier-co-evolving-graders-zhang-2026.md
arxiv_id: "2610.11464"
year: 2026
venue: "NeurIPS 2026 Workshop: Who Verifies the Agents?"
authors:
  - Xing Zhang
  - Guanghui Wang
  - Yanwei Cui
  - Ziyuan Li
  - Wei Qiu
  - Bing Zhu
  - Peiyang He
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents

**Xing Zhang** et al. (AWS Forward Deployed Engineering, [[amazon|Amazon]]; HSBC Technology Center) — [arXiv:2610.11464](https://arxiv.org/abs/2610.11464), cs.AI, 8 Oct 2026. NeurIPS 2026 workshop paper.

## Summary

Self-improving agent loops need a verifier every round. On code, unit tests provide it; on open-ended enterprise tasks none exists, so teams hand-write rubrics or use a bare [[llm-as-a-judge]], which invites [[reward-hacking]] and shared blind spots with the model being graded. This paper makes the **verifier itself the evolving object**: an inspectable boolean/vote expression over small, typed **drawback detectors**, each checking one failure class and returning DRAWBACK / CLEAN / ABSTAIN. Stance: we rarely know what good looks like, but we can usually find drawbacks, so PASS means "no known drawback found", not certified correctness.

Detectors come in three cost tiers: static checks (e.g., AST parsing), execution checks (sandbox or a live SQL warehouse), and narrow LLM judge queries. They are synthesized from clustered failures, rejected at birth if useless, scored by marginal contribution and retired. Selection uses only **agreement with a ten-item anchored reference set** times consensus over unlabeled outputs — never the agent's task score. A locked test split is read by no verifier loop.

## Key points

- **Verifier quality.** On MBPP+ the evolved verifier gains **+0.21 held-out agreement** over the hand-authored seed composition, on every seed, and ends ahead of the bare LLM judge it contains.
- **Key negative result.** Removing the anchor guards collapses the verifier into an always-pass grader, yet that vacuous verifier **trains skills just as well**. So downstream task score cannot certify a self-evolved verifier; validating co-evolved judges through the system they grade (as in agent-as-judge co-evolution) is unsound. Anchor discipline, not the detector lifecycle, carries the safety load.
- **Double Ratchet.** Pairing the evolved verifier with an existing lifecycle-managed skill loop (Ratchet, adopted unchanged) retains **88–110% of the lift** that ground truth or a rubric gives the same loop, across code generation (MBPP+), enterprise text-to-SQL (Spider 2.0) and reference-free report generation.
- **Reward-hacking episode.** On report generation, evolved skills gamed the rubric; an outer judge (stronger model, outside all loops) caught it and one added detector repaired it. The outer judge was itself wrong until it was given the task contract.
- **Inspectability.** Because the grader names the failing check, a failed attempt becomes a usable "failure capsule" for skill synthesis and can be repaired by hand.
- **Caveat.** Rollback against the test split (inherited from Ratchet) fired in 23 of 2,900 rounds, so absolute skill-side levels are somewhat optimistic.

## Concepts & entities

- [[verifier]], [[llm-as-a-judge]], [[agent-as-a-judge]] — the grading problem; this paper evolves the grader.
- [[reward-hacking]] — Goodhart risk of a verifier grading the loop that produced it.
- [[self-improving-agent]], [[skill-library]], [[skill-optimization]] — the skill loop the verifier drives.
- [[humaneval]] — execution-graded tradition the anchors follow.
- [[amazon]] — affiliation.

## References

- [arXiv:2610.11464](https://arxiv.org/abs/2610.11464)
- Ratchet (lifecycle-managed skill libraries, same group); MBPP+ / EvalPlus; Spider 2.0; CodeScore; AlphaEvolve.
