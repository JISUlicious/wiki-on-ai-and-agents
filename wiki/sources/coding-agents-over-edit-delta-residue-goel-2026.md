---
title: "How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - coding-agents-over-edit-delta-residue-goel-2026.md
arxiv_id: "2611.34875"
year: 2026
authors:
  - Aakash Goel
  - Benjamin Steenhoek
  - Yu Hu
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# How Much Do Coding Agents Over-Edit, and Why?

**Aakash Goel, Benjamin Steenhoek, Yu Hu** ([[microsoft|Microsoft]]) — [arXiv:2611.34875](https://arxiv.org/abs/2611.34875), cs.SE, 25 Nov 2026. Hypotheses pre-registered.

## Summary

Agent patches are larger than developers' patches, and this is usually read as "over-editing". Patch size, though, does not show whether the extra edits are needed, what kind they are, or which step of the trajectory wrote them. The paper introduces **Delta Residue Attribution (DRA)**, which works in four steps:
1. Replay a resolved agent trajectory with line-level blame after every step.
2. Split the final patch into independently revertible *units* (contiguous changed blocks).
3. Trace each unit to the step that wrote it and label that step DEBUG, FIX or CLEANUP, using rules plus an [[llm-as-a-judge|LLM judge]].
4. Revert each unit and rerun the task tests, in the tradition of delta debugging.

The share of needed units is the **necessity precision NP**; NP_code counts only code units. Developer patches are graded the same way as a baseline. LLM-written behavioral probes (modeled on PatchDiff) check the "unneeded" verdicts.

The data: 7,660 resolved [[github-copilot|GitHub Copilot]] CLI trajectories from 18 frontier models, on [[swe-bench-verified|SWE-bench Verified]] (6,728) and DeepSWE (932).

## Key points

- **Most extra lines are not extra code on SWE-bench Verified.** Of the extra edits, 61% are tests and 13% documentation. On the harder DeepSWE, 58% of extra edits are code.
- **Agents' code is at least as necessary as developers'.** Mean NP_code is 0.887 for agents vs. 0.864 for developers on SWE-bench Verified, where 11 of 18 models leave less unneeded code than developers. On DeepSWE it is 0.797 vs. 0.785, and no model is significantly above developers.
- **Residue still matters.** On average 11% of an agent patch's code units are unneeded, and 89% of those change behavior, so they are not harmless no-ops.
- **Agent-written tests are useful.** They catch 68% of injected bugs, against 77% for the task tests. 5% of injected bugs are caught only by the agent's tests.
- **Where the residue comes from.** Debug steps (explore, reproduce, probe) write almost none of the unneeded code: 154 of 3,987 units. Fix steps write 83%. So over-editing is mainly a model behavior inside the fix, not leftover debugging that a harness could simply clean up.
- **Model differences.** Code necessity varies a lot across models. It is uncorrelated with resolve rate on SWE-bench Verified (Spearman −0.10) and anti-correlated on DeepSWE (−0.59, p = 0.01).
- **Automatic removal** (2,495 eligible SWE-bench Verified patches):
  - DRA-style pruning with only the tests the agent can see (its own and the repository's): 67% recall, 46% precision, and 89% of pruned patches still resolve.
  - Asking the agent to audit its own diff: 66% precision but only 36% recall.
  - Stopping early barely changes NP_code (0.700 to 0.710).
- **Recommendations.** Benchmarks should report code necessity next to resolve rate. Over-editing should be addressed through model training and harness-level pruning.
- **Caveats.** NP inherits the blind spots of the test oracle, so the unneeded share is treated as an upper bound on true excess. Only resolved trajectories are analyzed, and 96.7% of SWE-bench Verified trajectories replay exactly.

## Concepts & entities

- [[swe-bench-verified]], [[swe-bench]] — the main benchmark; the paper argues resolve rate alone is insufficient.
- [[agent-evaluation]] — proposes code necessity as an extra metric.
- [[code-generation]] — repository-level patch quality.
- [[agentic-harness-engineering]] — harness-level pruning as a remedy.
- [[llm-as-a-judge]] — step-role labeling and behavioral probes.
- [[github-copilot]], [[microsoft]] — agent studied and affiliation.

## References

- [arXiv:2611.34875](https://arxiv.org/abs/2611.34875)
- Zeller and Hildebrandt, *Simplifying and Isolating Failure-Inducing Input* (delta debugging, 2002).
- Jimenez et al., *SWE-bench* (2024); Wang et al., *PatchDiff* (2026); Luo et al., *RECAP* (2026); Whitfill et al. (2026) on unmergeable SWE-bench patches.
