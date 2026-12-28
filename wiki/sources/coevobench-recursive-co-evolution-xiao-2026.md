---
title: "CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?"
type: source
created: 2026-12-16
updated: 2026-12-28
sources:
  - coevobench-recursive-co-evolution-xiao-2026.md
arxiv_id: "2611.27116"
year: 2026
authors:
  - Chuan Xiao
  - Baojie Wang
  - Haizhao Fan
  - Hongzhe Du
  - Xander Xu
tags:
  - 2026
status: complete
importance: medium
---

# CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?

**Chuan Xiao, Baojie Wang** (equal), Haizhao Fan, Hongzhe Du, Xander Xu ([[zhejiang-university|Zhejiang University]], [[alibaba|Alibaba Group]], [[shanghai-jiao-tong-university|SJTU]]) — [arXiv:2611.27116](https://arxiv.org/abs/2611.27116), cs.AI, 20 Nov 2026. Code: AlibabaResearch/CoEvoBench.

## Summary

An agent's performance depends on both its model weights and its harness (the code that mediates tool and environment interaction). Existing automated-research benchmarks cover one side only: [[posttrainbench|PostTrainBench]]-style suites train the model with the harness fixed; Meta-Harness-style systems tune the harness with the model fixed. CoEvoBench gives an LLM "researcher" both levers and asks it to improve a target agent round after round, treating this as a measurable form of [[recursive-self-improvement]].

Each run starts from a base model (Qwen3.5-9B-Base or MiniCPM5-2B-Base) plus an initial harness. Within **24 hours, four NVIDIA H20 GPUs and a $100 teacher-model budget** (a fixed Qwen3.8-27B teacher), the researcher reads traces, edits the harness, trains, compares candidates on a selection set with score-only feedback, and nominates one model–harness pair, which is scored on held-out tasks. Domains: [[swe-bench-verified|SWE-bench Verified]], TB-Lite ([[terminal-bench]]), [[appworld|AppWorld]], τ²-bench Telecom ([[tau-bench]]) and BFCL-V4. Researchers: Kimi K3, Qwen3.8-max, GLM-5.3, Claude Opus 5 and [[gpt-6-astra|GPT-6 Astra]], three runs each per domain.

## Key points

- **Spread.** Measured against Qwen3.5-9B-Instruct with a reference harness, GPT-6 Astra closes over four fifths of the gap, Claude Opus 5 over half, the other three under a third. On AppWorld, Astra and Opus beat the reference system from a starting score of zero.
- **Domain decides.** Interaction tasks separate the field (Astra closes most of the gap on τ²-Telecom and nearly all of it on BFCL-V4; 96.1% on Telecom with the 2B target). Coding compresses it: Opus and Astra tie on SWE-bench Verified, and the best closes only about half the gap on TB-Lite. With the 2B target, no researcher exceeds 10% on SWE-bench Verified or 2% on TB-Lite.
- **Training fails on long-horizon coding.** Harness revisions add 12.4 (SWE-bench Verified) and 13.8 (TB-Lite) points, but every trained checkpoint is worse than Base on the selection set; Astra trains in every coding run and submits Base weights all six times. All researchers use offline fine-tuning; none uses RL.
- **Alternation on interaction tasks.** The harness makes the environment usable (authentication, pagination, history management), then training teaches the model to act in it. Training carries over 80% of the gain on BFCL-V4; the harness carries most of it elsewhere. In one Opus AppWorld run, harness edits move test success 0/51 → 3/51 and training then to 12/51.
- **Diminishing returns.** In improving runs the first candidate delivers about three quarters of the total gain and is the largest step in 25 of 28 reviewed runs. The share of candidates that set a new best halves from the first to the second half of iteration. Late gains come from coordinated updates (revise harness, then retrain for it).
- **Main conclusion.** Current LLMs make a strong first improvement but rarely turn feedback from an improved system into the next gain. Weaker researchers run experiments whose results do not change their decisions.

## Concepts & entities

- [[automated-ai-research]] — an LLM researcher improving a target agent's weights and harness; see also [[harness-evolution]].
- [[recursive-self-improvement]], [[self-improving-agent]] — the loop being measured.
- [[agentic-harness-engineering]], [[agent-benchmark]], [[posttrainbench]] — harness side, benchmark family, closest model-side prior.
- [[supervised-fine-tuning]], [[agentic-rl]] — training lever (SFT used; RL never chosen).
- [[swe-bench-verified]], [[terminal-bench]], [[appworld]], [[tau-bench]] — evaluation domains.
- [[gpt-6-astra]], [[qwen]] — researcher model; target model family.
- [[alibaba]], [[zhejiang-university]], [[shanghai-jiao-tong-university]] — affiliations.
- [[benchmark]] — index of the benchmarks covered in this wiki.

## References

- [arXiv:2611.27116](https://arxiv.org/abs/2611.27116)
- PostTrainBench; RSIBench-Data; Meta-Harness; DarwinX (as cited in the paper).
