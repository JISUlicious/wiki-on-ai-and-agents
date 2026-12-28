---
title: "ComputeWise: Measuring and Fixing GPU Waste by AI Research Agents"
type: source
created: 2026-12-16
updated: 2026-12-28
sources:
  - computewise-gpu-waste-research-agents-pakhomov-2026.md
arxiv_id: "2611.31027"
year: 2026
authors:
  - Egor Pakhomov
  - Nina Pakhomova
  - Anurag Koul
  - Shafiq Joty
  - Erik Nijkamp
tags:
  - 2026
status: complete
importance: medium
---

# ComputeWise: Measuring and Fixing GPU Waste by AI Research Agents

**Egor Pakhomov** et al. (Salesforce AI Research; Datadog) — [arXiv:2611.31027](https://arxiv.org/abs/2611.31027), cs.AI, 23 Nov 2026. Code: SalesforceAIResearch/computewise.

## Summary

Research-agent benchmarks score the answer an agent reaches, not how it used the GPUs it was given, even though GPU time costs far more than tokens. GPU utilization is a poor proxy: a GPU can be busy with runs the answer never needed. ComputeWise measures **wall-clock time to a correct answer**, reported as a ratio to a careful reference schedule (1.0 = matches it, 2.0 = twice as long). It runs on a **simulated GPU** that replays recorded training/evaluation runs (from MLS-Bench and the modded-nanogpt repo) to the agent's own code at their recorded pace and with their recorded numbers, so the correct answer is known in advance and hundreds of runs need no real GPUs.

Motivating example: asked which of nine optimizers to adopt, Claude Opus 5.5 trained all 50 runs to completion with GPUs 93% busy and answered correctly after **19.0 hours**; a careful schedule that stops runs once the rule rules a candidate out takes 4.0 hours. Tokens cost ~$2; the GPU time held cost ~$520 at cloud prices.

## Key points

- **Benchmark.** Nine tasks (KV-cache results tables, a KV acceptance gate, optimizer adoption, precision stopping, data filtering) on four simulated H100s (eight on one task), selected from 28 realistic designs because waste survived simple fixes. The authors stress the tasks do not estimate how often research agents waste compute.
- **Where time goes (no help, 148 runs, eight models).** 52% of held GPU time went to work the answer needed, 22% to unneeded work, 26% idle. One run in four took ≥2× the comparison schedule; one in fourteen >4×. Only ~5% was a GPU idle beside a ready job; most idle time was waiting behind a late-started long job.
- **Failure patterns.** On results tables, agents started the one 8.1-hour evaluation late (median 3.4 h in). On many-candidates adoption, 68% of capacity went to candidates already ruled out; GPT-6 Astra kept GPUs 98% busy and still took 18.1 h (reading ~4.6–4.8).
- **Simple fixes fail.** A "keep every GPU busy" hint, an in-machine SLURM-like scheduler, or "finish as fast as you can" cut idle-beside-ready-job time (5.9% → 0.5% / 2.6%) but raised unneeded work from 21% to 26% / 25%, because agents launched everything on offer. This matches prior reports that utilization reminders lowered MLE-bench scores.
- **Harness.** The agent first writes a plan: each job's role ("check" = cheapest result that could rule a candidate out, or "needed"), guessed length, and log lines that decide early. A 3,634-line deterministic Python program then dispatches jobs (longest remaining chain first), stops jobs that are no longer needed, corrects length estimates from logs, and wakes the agent only when a result needs judging. Example: Sonnet on the KV gate answered in 4.5 h (reading 0.96) vs. 9.7 h (2.07) without help.
- **Result.** Across five models the harness removed **over 80% of the extra time** to the answer; for four of five, a run costs under $15 in tokens and frees up to 57 GPU-hours.

## Concepts & entities

- [[automated-ai-research]] — GPU efficiency as a missing axis for research agents.
- [[agent-benchmark]], [[agent-evaluation]] — a cost/efficiency axis for research agents.
- [[mle-bench]] — prior benchmark whose idle-GPU findings this extends.
- [[recursive-self-improvement]] — context: agents doing ML research autonomously.
- [[agentic-harness-engineering]], [[plan-execute-verify-loop]] — plan-then-deterministic-dispatch harness design.
- [[claude-opus-5-5]], [[claude-sonnet-5-5]], [[gpt-6-astra]], [[claude-code]], [[openai-codex]] — evaluated models and harnesses.
- [[benchmark]] — index of the benchmarks covered in this wiki.

## References

- [arXiv:2611.31027](https://arxiv.org/abs/2611.31027)
- MLE-bench (Chan et al., 2025); RE-Bench (Wijk et al., 2024); MLAgentBench (Huang et al., 2024); MLS-Bench (Lyu et al., 2026); modded-nanogpt (Jordan et al., 2024).
