---
title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - freehand-bitter-lesson-agent-harnesses-zeng-2026.md
arxiv_id: "2612.02442"
year: 2026
authors:
  - Zezi Zeng
  - Yuke Zhao
  - Muzhao Tian
  - Yifan Yang
  - Bohan Zhuang
  - Jihua Zhu
  - Chong Luo
  - et al.
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Freehand: The Bitter Lesson Comes to Agent Harnesses

**Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, … Jihua Zhu, Chong Luo** (Xi'an Jiaotong University, [[zhejiang-university|Zhejiang University]], [[fudan-university|Fudan University]], [[microsoft-research|Microsoft Research Asia]]) — [arXiv:2612.02442](https://arxiv.org/abs/2612.02442), cs.AI, v2 9 Dec 2026. Code: github.com/microsoft/FreeHand.

## Summary

Mainstream harnesses decide three things for the model before it sees the task. **Strategy:** detailed rules, workflows and runtime reminders. **Execution:** 20+ preset tools and fixed timeouts. **Memory:** auto-compaction at a fixed context threshold. The paper argues that, in the spirit of Sutton's Bitter Lesson, these presets help weaker models (a crutch) but hold back frontier models (a cage).

**Freehand** follows one rule: *give the model a shell, its own memory, and a meter, and let it decide everything else.*
- A ~200-word runtime description and no workflow rules.
- A single bash tool whose timeout the model sets for each command.
- The conversation history kept as an editable file in the provider's native message format, so the model prunes its own context through bash. It can even insert screenshots into its context, which gives it vision without a vision tool.
- A meter after every turn reporting context size, tokens, cost and elapsed time.

The host still enforces permissions, sandboxing and total budgets.

## Key points

- **Setup.** GPT-6-astra and Claude Opus 5.5 on five benchmarks: Terminal-Bench 4 (63 tasks), Terminal-Bench Science (70), Agents' Last Exam (105), OSWorld 2.1 (108) and AutomationBench (600). Gemini 4 Carbon is added on TB4, for 11 settings and 191 evaluation rounds.
- **Headline.** Freehand beats each model's first-party harness ([[codex-cli|Codex]], [[claude-code|Claude Code]], [[gemini-cli|Gemini CLI]]) in all 11 settings: +5.1 pp on average at 45% lower cost ($3.89 vs. $7.14 per task). Averaged over the 10 Astra/Opus settings, it scores 63.2% vs. 58.4% (first-party), 59.3% ([[pi-mono|Pi]]), 57.4% (DeepSeek Harness) and 56.8% ([[opencode|OpenCode]]), at $3.41 per task vs. $6.48, $4.59, $13.31 and $5.06. Its runtime is also the fastest. All gains are significant at p < 0.001.
- **Where the savings come from.** The static per-turn prefix shrinks from about 5.2K–15.1K tokens to about 0.35K. Cumulative input tokens fall 44–91% against first-party harnesses; on OSWorld 2.1 with Astra, 12.51M becomes 1.12M. Models write scripts at their own level of abstraction: one GUI script executed 316 actions in 139 calls.
- **Ablations (GPT-6-astra).**
  - Replacing self-management with 90%-threshold auto-compaction leaves accuracy unchanged but costs 18% more on ALE and 5% more on TB4.
  - Putting Codex's prompt and tools back inside the Freehand loop costs 3.8 pp on ALE at +67% cost, and 2.5 pp on TB4 at +52% cost.
  - mini-swe-agent, also bash-only but with a six-step checklist and a fixed 30-second timeout, trails Freehand by 3.5 pp at 30% higher cost.
- **Fixed-timeout pathology.** Under a 30-second cutoff, one TB4 run turned a single wait into 334 polling calls, at more than 10× the cost of an agent that set its own timeout.
- **Crutch to cage.** On TB4 with lower-tier models, first-party harnesses beat Freehand by 5.1–6.7 pp (GPT-6 Sol, Claude Sonnet 5.5, DeepSeek V4.1 Flash). With frontier models the order reverses: +2.5 to +7.6 pp for Freehand. The authors' conclusion: as models grow stronger, the best harness is the one that decides the least.
- **Prompt-induced failures.** Codex's system prompt alone, swapped into Freehand, caused a Turn-1 false refusal on a benign protein-docking task in 10/10 runs. Freehand passed 10/10. Product-oriented prompts also made Codex stop and ask the user rather than switch to allowlisted data sources.

## Concepts & entities

- [[harness-evolution]] — a minimal-harness counterpoint: let the model decide instead of presets.
- [[agentic-harness-engineering]] — the paper argues for minimal harnesses with model-side control.
- [[context-compaction]] — threshold compaction replaced by model-managed context.
- [[code-as-harness]], [[codeact]] — a shell or code as the single action space instead of a tool zoo.
- [[agent-computer-interface]] — the interface design debate (tool suite vs. one primitive).
- [[terminal-bench]], [[osworld]], [[agent-evaluation]] — benchmarks used.
- [[gpt-6-astra]], [[claude-opus-5-5]] — frontier models evaluated.
- [[codex-cli]], [[claude-code]], [[gemini-cli]], [[opencode]], [[pi-mono]] — baseline harnesses.
- [[microsoft-research]], [[zhejiang-university]], [[fudan-university]] — affiliations.

## References

- [arXiv:2612.02442](https://arxiv.org/abs/2612.02442)
- Sutton, *The Bitter Lesson* (2019).
- Yao et al., *ReAct* (2023); Yang et al., *SWE-agent* (2024).
- Compare [[harnesstax-coding-agent-harness-cost-pan-2026]]: an independent study finding that harness choice mostly moves cost, not success.
