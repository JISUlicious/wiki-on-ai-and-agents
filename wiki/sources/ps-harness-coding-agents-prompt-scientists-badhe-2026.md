---
title: "Do We Need Specialized Prompt Optimizers Anymore? A Prompt Harness for Turning Coding Agents into Prompt Scientists (PS-Harness)"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - ps-harness-coding-agents-prompt-scientists-badhe-2026.md
arxiv_id: "2612.22663"
year: 2026
authors:
  - Sanket Badhe
  - Deep Shah
  - Nehal Kathrotia
  - Priyanka Tiwari
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# PS-Harness: Coding Agents as Prompt Scientists

**Sanket Badhe, Deep Shah, Nehal Kathrotia** ([[google|Google LLC]]), **Priyanka Tiwari** ([[purdue-university|Purdue University]]) — [arXiv:2612.22663](https://arxiv.org/abs/2612.22663), cs.CL, 14 Dec 2026. Preprint.

## Summary

The paper asks whether an ordinary coding agent with file and shell tools can replace dedicated [[prompt-optimization|prompt optimizers]] when only 50–500 evaluation calls are allowed. It finds two opposite failure modes. MIPROv2, TextGrad and [[gepa|GEPA]] overspend the budget and write long prompts. A coding agent left to itself respects the budget but overfits, and copies names from the training data into the prompt.

**PS-Harness** wraps the unmodified agent in a command-line tool with three gates. Its main measured advantages are budget compliance and short prompts. Averaged over all 17 settings, its accuracy is close to the best alternatives, not ahead of them.

## Key points

- **Three gates.** *Length:* drafts over 140 words (QA) or 160 words (other tasks) are rejected at no evaluation cost. *Paired screening:* a draft must improve a few failing items without breaking a few passing ones. *Sequential validation race:* the draft is scored in chunks on a hidden validation slice and dropped early if it trails the current best.
- **Setup.** Three benchmarks: HotpotQA (300 test items), IFBench (100) and PUPA privacy redaction (100, or 50 in the target-model sweep). The budget sweep uses Gemini 3.5 Pro as optimizer and Gemini 3.1 Flash-Lite as target.
- **Budget compliance over 17 settings.** MIPROv2 and TextGrad stay within budget in 1 of 17 runs, GEPA in 2, and both coding agents in all 17. PS-Harness spends 78% of the budget on average.
- **Budget sweep, selected rows** (primary test score in %, seed 0; HotpotQA exact match, IFBench loose accuracy, PUPA aggregate):

| Task, budget | MIPROv2 | TextGrad | GEPA | Unconstrained agent | PS-Harness |
|---|---|---|---|---|---|
| HotpotQA, 50 | 61.7 | 64.0 | 61.3 | **68.7** | 65.0 |
| HotpotQA, 500 | 62.3 | 65.3 | 62.3 | **66.3** | 61.7 |
| IFBench, 50 | 57.0 | 64.0 | 61.0 | 66.0 | **68.0** |
| IFBench, 150 | 56.0 | 59.0 | 61.0 | 56.0 | **64.0** |
| IFBench, 500 | 63.0 | 56.0 | 61.0 | **66.0** | 65.0 |
| PUPA, 250 | 95.2 | 96.0 | **97.1** | 92.3 | **97.1** |

- **Mean over all 17 settings:** Unconstrained 83.4, GEPA 83.2, PS-Harness 82.5, TextGrad 79.5, MIPROv2 76.8. Mean prompt length is 88 words for PS-Harness against 268 for both GEPA and the unconstrained agent, and 409 for TextGrad. The 2,329-word maximum is TextGrad with Claude Sonnet 4.5 on PUPA.
- **Three seeds at budget 50.** PS-Harness scores 64.2 ± 0.7 (HotpotQA), 61.0 ± 6.2 (IFBench) and 97.7 ± 0.4 (PUPA). The paper reports a macro-average of 74.3 against 72.9 for GEPA. The unconstrained agent's 65.7 / 63.7 / 95.3 average to 74.9 (computed here), a comparison the paper does not state.
- **Leakage.** On PUPA at budget 250 the unconstrained agent's prompt grows to 388 words and its zero-leakage rate falls to 78%, against 98% for PS-Harness. The authors find no training PII in PS-Harness prompts. Removing the length gate brings some back.
- **Weak case.** With Gemma 4 26B as target, PS-Harness stops at a 33-word prompt and scores 61.2, against 85.3 (GEPA) and 85.7 (unconstrained).
- **Optimizer cost.** The saving is in target-model calls only. PS-Harness uses about 74k uncached and 1.05M cached optimizer tokens per run, against 9k–21k for the specialized methods.
- **Limitations.** Only tasks with programmatic checkers and single system prompts are covered. The ten-model sweep is PUPA only, at budget 50. Most cells are one seed on 50–300 test items.

> [!note] Newsletter vs paper
> "Matched or beat specialized optimizers" does not hold everywhere. On HotpotQA at budget 500 PS-Harness is below all three (61.7 vs. 62.3–65.3), and GEPA has the higher 17-setting mean while overspending. On IFBench it beats every *specialized* optimizer at every budget, but the unconstrained agent edges it at 500. Final prompts run from 33 to 160 words, not 35–113; the lower range covers only the main budget sweep.

## Concepts & entities

- [[prompt-optimization]], [[gepa]], [[dspy]] — the methods tested; budgets here are far below those in [[gepa-agrawal-2025]] (1,839–7,051 rollouts), so the results do not overturn that paper.
- [[coding-agents-strong-prompt-optimizers-singh-2026]] — CASD, an earlier case for coding agents as optimizers, without a validation gate. PS-Harness shows what such an agent can leak or overfit.
- [[winners-curse-self-improvement-loops-hu-2026]] — why small validation slices (12 items at budget 50) make selection noisy.
- [[agentic-harness-engineering]] — the constraint sits in the environment, not in the agent. Badhe and Tiwari also wrote [[skill-state-scalable-long-horizon-agent-skills-badhe-2026|SKILL.state]].

## References

- [arXiv:2612.22663](https://arxiv.org/abs/2612.22663)
- Agrawal et al., *GEPA* (2025); Opsahl-Ong et al., *MIPROv2* (2024); Yuksekgonul et al., *TextGrad* (2025).
