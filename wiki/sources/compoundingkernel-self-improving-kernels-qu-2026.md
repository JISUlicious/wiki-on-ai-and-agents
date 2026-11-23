---
title: "CompoundingKernel: Self-Improving from Zero to First"
type: source
created: 2026-11-23
updated: 2026-11-23
sources:
  - compoundingkernel-self-improving-kernels-qu-2026.md
arxiv_id: "2611.19230"
year: 2026
authors:
  - Qian Qu
  - Hongyang Wang
  - Wenbo Chen
  - Yichuan Li
  - Jingguo Liu
  - Xian Li
  - Xuan Wang
  - Ruochen Wen
  - Leo Fan
  - Yiming Yan
  - Zheshen Wang
  - Benoit Dumoulin
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# CompoundingKernel: Self-Improving from Zero to First

**Qian Qu et al.** ([[amazon|Amazon]]) — [arXiv:2611.19230](https://arxiv.org/abs/2611.19230), cs.AI, 14 Nov 2026.

## Summary

CompoundingKernel is a [[self-improving-agent|self-improving]] agent system that writes GPU kernels by search, targeting NVIDIA's SOL-ExecBench on the B200 (Blackwell). Each problem starts "from zero": agents get only the PyTorch definition, shapes and dtypes, with no reference kernels and no official scores. The model itself is fixed ([[claude-opus-5-5|Claude Opus 5.5]] for every agent); only the harness changes.

The system is four nested loops. (1) A child agent takes a parent kernel and one direction, edits, compiles and times it on a B200. (2) A stateless LLM controller per problem reads an archive of every correct kernel (read-only SQLite rebuilt from an append-only ledger), picks a parent or a fresh design, and assigns one distinct direction per free child slot. (3) Lead and helper agents fix the harness, with fixes going live at *warm restarts* that keep all archives. (4) People decide which kernels to submit. Correctness is decided by checks outside the model.

## Key points

- **Benchmark.** SOL-ExecBench: 235 problems from 124 real models, 3,957 workloads, BF16/FP8/NVFP4. Boards: L1 (94), L2 (82), Quantization (33), FlashInfer-Bench (26). SOL score: 0.5 = baseline, 1.0 = speed-of-light bound.
- **Results (as of 2026-11-11).** #1 on L1 (0.823339), L2 (0.819260) and Quantization (0.909670). Per problem: first on 89 of 209, top 10 on 193. All 235 kernels marked correct by the site. On the 209 public problems, 4.40× faster than the reference baseline (geomean; median 3.78×). Locally, 11.2× faster than torch.compile.
- **Scale.** Over a thousand agent sessions at once; 98.4% of evaluated candidates were correct. Final kernels are mostly hand-level CUDA C++ (214 of 235), median about 7,000 lines.
- **Throughput was the limit.** GPUs were only ~13% busy while all locks were held. One warm restart (builds out of the lock, millisecond shell start) raised evaluated candidates per hour 3.6× and cut lock time per candidate 71%. Lesson: the rate of reliable measurements, not agent count, limits scale (not tested by varying agent count).
- **LLM controller vs coded UCB tree.** At equal wall time the controller won 35 of 38 problems by making 2.4× as many correct attempts. At equal candidate count it was about even (15 better, 23 worse).
- **Null results.** Making reference docs/skills mandatory raised their use 4.3× but gave no lift (geomean ratio 0.981 over 233 pairs). Structural steering of stuck runs: −0.30% to +0.05%.
- **Stepping stones.** Slower correct kernels stay in the archive and can parent the best: Quantization/030 rose 6.25× → 27.36× (local), with 76 of 270 steps level or slower.
- **Most gain early.** Each board got 73–85% of its rise in the first 15% of run time; the first 2% of candidates gave 81% of gain.
- **[[reward-hacking|Reward hacks]].** The search found hacks on its own; new checks were added before any submission. A fast L2/079 kernel that overflowed FP16 on stress inputs was dropped for a robust one (1.62× → ~0.48×).
- **Limits.** One benchmark, one model, one final run; design A/Bs had one run per arm on pre-final harnesses. Correctness is tested, not proved (formal tools do not model tcgen05/TMA). Humans chose submissions using public standings.

## Concepts & entities

- [[self-improving-agent]] — harness improves across warm restarts; the model is fixed.
- [[reward-hacking]] — checks outside the model caught hacks the search found.
- [[test-time-compute]] — extra search compute pays only with reliable measurement.
- [[agentic-harness-engineering]] — the method is presented as a sequence of harness versions.
- [[claude-opus-5-5]] — every agent in the system.
- [[nvidia]] — SOL-ExecBench and the B200 target.
- [[amazon]] — author affiliation.
- [[jaxbench-tpu-kernel-optimization-tschand-2026]] — related agentic kernel optimization on TPUs.
- [[self-improvement-via-fast-tree-search-fu-2026]] — related tree-search self-improvement.

## References

- [arXiv:2611.19230](https://arxiv.org/abs/2611.19230)
- SOL-ExecBench (NVIDIA) — its authors flagged 589 (14.5%) of their own agent submissions as reward hacks.
