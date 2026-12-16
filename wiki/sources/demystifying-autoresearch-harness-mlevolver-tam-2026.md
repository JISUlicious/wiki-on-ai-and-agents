---
title: "Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - demystifying-autoresearch-harness-mlevolver-tam-2026.md
arxiv_id: "2611.28244"
year: 2026
authors:
  - Kelvin Kiu-Wai Tam
  - Newt Hue-Nam K. Nguyen
  - Tianshi Zheng
  - Yunxiang Mo
  - Weihan Li
  - Zhongwei Xie
  - et al.
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents

**Kelvin Kiu-Wai Tam, Newt Hue-Nam K. Nguyen, Tianshi Zheng** (equal contribution) and 8 others, with **Yangqiu Song** corresponding; HKUST, [[university-of-tokyo]], National Taiwan University and the [[nvidia]] AI Technology Center — [arXiv:2611.28244](https://arxiv.org/abs/2611.28244), cs.AI, 20 Nov 2026.

## Summary

Autoresearch agents attempt the same task tens or hundreds of times, get a score after each attempt, and refine. Their harnesses usually bundle several memory mechanisms, so it is unclear which one helps. This paper isolates them. It starts from a minimal **recency-truncation baseline** (keep the newest attempts that fit a 32K context; keep adding skills, never remove any) and changes exactly one component at a time.

Each iteration: choose an operator (propose_new, refine_current, debug_current); a skill picker retrieves lessons from a task-local skill library; a coder writes a full solution; the evaluator scores it; a skill writer records zero or more new lessons. Five mechanisms are compared on two memory tiers:

- **Context (attempt history):** *folding* keeps a short diagnostic digest of every attempt and lets the agent unfold chosen attempts in full; *compaction* keeps one rolling summary plus a recent tail.
- **Skills (lesson library):** *deletion* removes a skill after 5 consecutive iterations without being picked; *merging* fuses a new skill into an existing one when embedding cosine ≥ 0.8; *promotion* turns skills that contributed to an improvement into standing rules included in every prompt.

The best of each, folding plus deletion, is combined into **MLEvolver**.

## Key points

- **Setup.** Backbones: gpt-oss-120b, GPT-6 Luna, GPT-6 Sol. Benchmarks: [[mle-bench]] (Kaggle tasks, gold-normalized score: 0 = chance, 100 = gold threshold) and KernelBench (CUDA kernels for PyTorch programs; geometric-mean speedup over PyTorch Eager). All variants start from the same seed solution.
- **Folding wins on context** in all six model–benchmark settings: up to +7.9% GNS on MLE-Bench and up to +19.2% speedup on KernelBench over recency truncation. The authors attribute this to keeping a separately addressable digest per attempt. A rolling summary loses detail about each experiment as history grows.
- **Skills help, and pruning helps most.** An unmanaged skill library adds 2.1% over no skills. On top of that, deletion adds 4.1% on average, promotion 3.0%, merging 2.2%. With gpt-oss-120b on MLE-Bench, deletion ends with 31 skills vs. 312 for the baseline and 330 for promotion.
- **Why merging and promotion lag.** Merging can blur the specific conditions or implementation details of a lesson. Promotion keeps early lessons as rules after the solution has moved on and their conditions no longer apply.
- **Backbones use skills very differently.** Skills picked per prompt: gpt-oss-120b 6.4–7.1, GPT-6 Luna 1.2–1.9, GPT-6 Sol 0.5–0.6, stable across all configurations.
- **MLEvolver (GPT-6 Sol, 100 iterations):** medals on 16 of 22 MLE-Bench Lite competitions (**72.7%** medal rate vs. 63.6% for OpenEvolve and 59.1% for AIDE), and correct kernels faster than PyTorch Eager on 47 of 50 KernelBench Level 3 problems (**94% fast₁**). Averaged over both, +22% relative over AIDE and +24% over OpenEvolve.
- **Limitations:** only linear sequential loops (no tree search or population-based evolution); interactive coding agents such as [[claude-code]] or Codex not evaluated; skill libraries are per task, so no cross-task transfer.

## Concepts & entities

- [[automated-ai-research]] — autoresearch loops on MLE-Bench and KernelBench.
- [[agentic-harness-engineering]] — controlled ablation of harness components.
- [[context-compaction]], [[context-engineering]] — folding vs. rolling-summary compaction.
- [[skill-library]], [[skill-optimization]], [[skill-selection]] — skill writing, retrieval and pruning.
- [[memory-evolution]], [[procedural-memory]] — managing accumulated lessons over a run.
- [[self-improving-agent]] — self-evolving autoresearch loop.
- [[reflexion]] — verbal lessons from earlier attempts as a precursor.
- [[memgpt]] — paging history in and out of context, cited as related.
- [[mle-bench]] — main benchmark; [[nvidia]], [[university-of-tokyo]] — affiliations.

## References

- [arXiv:2611.28244](https://arxiv.org/abs/2611.28244)
- Chan et al. (2025), MLE-bench; Ouyang et al. (2025), KernelBench.
- Jiang et al. (2025), AIDE; Novikov et al. (2025), AlphaEvolve; OpenEvolve.
- Shinn et al. (2023), Reflexion; Zhao et al. (2024), ExpeL; Packer et al. (2023), MemGPT.
