---
title: Terminal-Bench
type: concept
created: 2026-06-19
updated: 2026-12-16
sources:
  - terminal-bench-benchmarking-agents-cli-merrill-2026.md
  - agentic-harness-engineering-lin-2026.md
  - self-harness-harnesses-that-improve-themselves-zhang-2026.md
  - meta-harness-lee-2026.md
  - natural-language-agent-harnesses-pan-2026.md
  - harnesstax-coding-agent-harness-cost-pan-2026.md
  - freehand-bitter-lesson-agent-harnesses-zeng-2026.md
  - seagym-self-evolving-agents-zheng-2026.md
  - coevobench-recursive-co-evolution-xiao-2026.md
status: complete
importance: medium
tags:
  - 2026
---

# Terminal-Bench

**Terminal-Bench** ([[terminal-bench-benchmarking-agents-cli-merrill-2026|Merrill et al. 2026]], Stanford / Laude Institute / Anthropic) is an agentic benchmark that evaluates [[llm-agent|LLM agents]] on **terminal/shell tasks** — driving a real command line to accomplish software and systems goals, scored by verifiable outcomes. **Terminal-Bench-2.0** has **89 hard CLI tasks** that no model fully resolves (frontier <65%, small models ~15%). Critically, the leaderboard is a **(harness × model) grid** — each entry pairs a scaffold with a model — with **Terminus 2** as the neutral reference scaffold and **Harbor** as the execution harness. This design makes it the de-facto proving ground for **[[agentic-harness-engineering|harness engineering]]**: with the base model held fixed and only the scaffold changing, Terminal-Bench deltas isolate the contribution of the harness (see [[harness-vs-model-attribution]]).

## Why it recurs in harness research

Nearly every harness-optimization paper in this wiki reports Terminal-Bench numbers, which makes it the shared yardstick for the field:

- [[agentic-harness-engineering-lin-2026|AHE]] — lifts pass@1 from a bash-only seed of 69.7% to 77.0% on Terminal-Bench 2, beating human-designed Codex.
- [[self-harness-harnesses-that-improve-themselves-zhang-2026|Self-Harness]] — a fixed LLM self-improves its harness (e.g. 40.5→61.9% held-out) across MiniMax-M2.5 / Qwen3.5 / GLM-5.
- [[meta-harness-lee-2026|Meta-Harness]] and [[natural-language-agent-harnesses-pan-2026]] also evaluate here.

Because gains transfer (frozen evolved harnesses also help on [[swe-bench|SWE-bench]]), Terminal-Bench results are read as evidence about harness *structure*, not just leaderboard position.

## Related

- [[agentic-harness-engineering]] — the research area Terminal-Bench primarily serves.
- [[agent-benchmark]] — the broader category; cf. [[swe-bench]], [[gaia]], and ALE ([[agents-last-exam-sun-2026|Agents' Last Exam]]).
- [[code-as-harness]] · [[llm-agent]]

## References

- [[terminal-bench-benchmarking-agents-cli-merrill-2026]] — the benchmark's defining paper.
- [[agentic-harness-engineering-lin-2026]] · [[self-harness-harnesses-that-improve-themselves-zhang-2026]] · [[meta-harness-lee-2026]] · [[natural-language-agent-harnesses-pan-2026]]
- [[harness-vs-model-attribution]] — using Terminal-Bench's grid to separate scaffold from model.

> [!note] As an eval substrate
> [[agent-evaluation-readiness-checklist-langchain-2026|LangChain's checklist]] recommends cherry-picking and adapting individual Terminal-Bench tasks rather than running the benchmark in aggregate — *"Don't run full benchmarks in aggregate."* See [[agent-evaluation]].

## Related 2026 sources

- [[xyeval-agents-say-yes-to-bad-advice-wu-2026]] — DeepMind: a plausible wrong user hint cuts agent scores up to 46.7%; warning prompts only partly help
- [[skill2env-capability-oriented-environment-synthesis-allspark-2026]] — Skill2Env: 3K public skills hardened into executable tasks; Terminal-Bench 2.1 44.9→58.4 (no distillation control)
- [[using-claude-code-spending-your-effort-shihipar-2026]] — Shihipar: on Terminal-Bench 3.0, more effort buys verification and edge-case testing, not better approaches
- [[harnesstax-coding-agent-harness-cost-pan-2026]] — HarnessTax: 8 models × Claude Code / Codex CLI / Pi; harness barely moves success but changes cost up to 5.1×, mostly from re-sent context
- [[freehand-bitter-lesson-agent-harnesses-zeng-2026]] — Freehand: shell + self-managed memory + a meter beats first-party harnesses in all 11 settings (+5.1 pp at 45% lower cost)
- [[seagym-self-evolving-agents-zheng-2026]] — SEAGym: RL-style evaluation environment for harness-updating agents; AHE alone improves validation, ID and OOD (40.0 → 57.1 val)
- [[coevobench-recursive-co-evolution-xiao-2026]] — CoEvoBench: LLM researcher co-evolves a target agent's weights and harness in 24 h on 4 GPUs; harness edits help coding, training does not
