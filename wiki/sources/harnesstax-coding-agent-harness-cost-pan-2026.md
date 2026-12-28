---
title: "HarnessTax: How Much Does the Harness Matter for Coding Agents?"
type: source
created: 2026-12-16
updated: 2026-12-28
sources:
  - harnesstax-coding-agent-harness-cost-pan-2026.md
arxiv_id: "2612.05657"
year: 2026
authors:
  - Melissa Z. Pan
  - Shuo Yang
  - Negar Arabzadeh
  - Wei-Lin Chiang
  - [[ion-stoica]]
  - Matei Zaharia
tags:
  - 2026
status: complete
importance: high
---

# HarnessTax: How Much Does the Harness Matter for Coding Agents?

**Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, [[ion-stoica|Ion Stoica]], Matei Zaharia** ([[uc-berkeley|UC Berkeley]]; Chiang at Arena) — [arXiv:2612.05657](https://arxiv.org/abs/2612.05657), cs.AI, 3 Dec 2026. Dataset, code and trajectories released.

## Summary

The paper holds the model fixed and swaps the harness to measure what the harness contributes. It runs eight models (Claude Fable 5, Opus 4.8, Opus 5.5, Sonnet 4.6, Haiku 4.5, GPT-5.6 Sol and Luna, Kimi K3) in three production harnesses: [[claude-code|Claude Code]], [[codex-cli|Codex CLI]] and [[pi-mono|Pi]]. The benchmarks are SWE-bench Lite, Terminal-Bench 2.0, Terminal-Bench 4.0 and Terminal-Bench Science 0.1, for 7,092 runs in total; [[cursor|Cursor]] CLI is tested on a subset.

The main finding: **for a fixed model, the harness barely changes the success rate but changes cost a lot.** The authors call this extra cost the **harness tax**. Most of it comes from context that the harness re-sends on every call.

## Key points

- **RQ1, cost vs. success.** In 36 of 72 comparisons the success rates are statistically similar (gaps within 5%), yet costs differ by up to 5.1× (median 1.33×). On TB4, Claude Code with Fable 5 costs 2.1× as much as Pi ($26.26 vs. $12.24 per run) with only 1.3× the turns and no detectable success gap. Pi has four tools (read, write, edit, bash) and no built-in subagents, and it sits on the cost–success Pareto frontier on every benchmark.
- **RQ2, provider harnesses.** A model does not need its own provider's harness. The provider's harness costs more than Pi in 17 of 21 comparisons and never beats the best alternative on success by a detectable margin.
- **RQ3, where the cost comes from.** Each call re-sends the system prompt, tool definitions (including tools never called) and accumulated context. Cumulative context cost therefore grows roughly with the square of the number of calls. On short tasks, instructions and tool definitions dominate; on long tasks, accumulated context and output dominate. With GPT-5.6 Luna on SWE-bench Lite, Claude Code's subagents account for most of its 5.1× tax over Pi.
- **RQ4, when success differs.** Rarely. When it does, system-level features explain part of the gap: shrinking large image inputs, timing out hung commands. Codex also retries refused requests.
- **RQ5, one component at a time.** Each component is changed in isolation:
  - *Subagents:* enabling them in Codex raises cost 3.0× on TB2 with no success gain.
  - *Tool set:* a smaller tool set called directly, without Codex's JavaScript code mode, is cheaper in 10 of 12 comparisons (4 detectably so).
  - *Tool outputs:* capping them cuts cost.
  - *Tool descriptions:* trimming 492 tokens of description has no detectable effect.
  - *Compaction:* lowering Claude Code's threshold from 167K to 100.8K or 64.8K tokens on TB4 makes runs about 1.6× longer and 1.47–1.70× costlier, and lowers success by 13–24%. Never compacting (1M-token window) has no detectable effect.
- **Design implication.** Send a small core tool set and load other tool definitions on demand, as Claude Code's ToolSearch does. Trim earlier context, for example by masking old tool outputs. The subagent fan-out in today's general-purpose harnesses does not pay off on these workloads.
- **Limitations.** The study covers general-purpose harnesses only, not workload-tuned ones. Runs are expensive, so TB-Science and Cursor coverage is partial.

## Concepts & entities

- [[harness-evolution]] — what a harness adds (mostly cost), i.e. what evolution should target.
- [[agentic-harness-engineering]] — the paper is a controlled measurement of harness design choices.
- [[context-compaction]] — the compaction-threshold ablation.
- [[subagents]] — delegation adds cost without raising success.
- [[tool-search]] — loading tool definitions on demand as a remedy.
- [[context-engineering]], [[agent-computer-interface]] — what the harness sends on each call.
- [[terminal-bench]], [[swe-bench]], [[agent-evaluation]] — benchmarks; harness choice is a hidden variable in agent evaluation.
- [[claude-code]], [[codex-cli]], [[pi-mono]], [[cursor]] — harnesses compared.
- [[uc-berkeley]], [[ion-stoica]] — affiliation and author.
- [[benchmark]] — index of the benchmarks covered in this wiki.

## References

- [arXiv:2612.05657](https://arxiv.org/abs/2612.05657)
- Jimenez et al., *SWE-bench* (2024); Merrill et al., *Terminal-Bench 2.0* (2026).
- Sarkis (Anthropic, 2026), guidance on fewer subagents; Cemri et al. (2025), multi-agent failure taxonomy.
