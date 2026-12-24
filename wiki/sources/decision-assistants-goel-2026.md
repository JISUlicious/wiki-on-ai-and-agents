---
title: "Decision Assistants"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - decision-assistants-goel-2026.md
alphaxiv_slug: "2612.decision-assistants"
year: 2026
authors:
  - Shashwat Goel
  - Shashwat Chandra
  - Advay Pal
  - Albert Catalan-Tatjer
  - Nikhil Chandak
  - Jonas Geiping
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Decision Assistants

**Shashwat Goel, Shashwat Chandra, Advay Pal** (equal contribution), **Albert Catalan-Tatjer, Nikhil Chandak, Jonas Geiping** (ELLIS Institute Tübingen, MPI for Intelligent Systems, [[cmu|CMU]], CHOAM Technologies, Tübingen AI Center) — [alphaXiv 2612.decision-assistants](https://www.alphaxiv.org/abs/2612.decision-assistants), 22 Dec 2026. alphaXiv only, no arXiv ID. Code, data and weights released.

## Summary

The paper trains language models to answer "what will happen if I do this?" in free prose with stated uncertainty, leaving the choice to the user. Such answers cannot be checked directly. The authors' solution is **Reader Outcome Rewards (ROR)**: a second model reads the forecast and uses it to assign probabilities to hidden multiple-choice questions about what really happened. The accuracy of those probabilities (Brier skill score) is the reward.

On past decisions with known outcomes, RL with ROR improves all three trained models. **What is measured is forecasting, not decision quality:** no person used the assistant to make a decision.

## Key points

- **Data.** 6,500 training and 650 test samples in each of three domains: public decisions (news), personal decisions (Reddit posts with later updates) and scientific decisions (mostly *Nature Communications* papers). There are 2.7 downstream questions per sample on average, written and filtered by Claude and GPT models. Test decisions date from 1 October to 15 December 2026; training documents stop at June 2026.
- **Training.** Qwen 4 35B, Inkling 2 Mini and Inkling 2 Small (594B). The training reader is Claude Haiku 5.5, which also gives small penalties for poor writing. Reported results use a different reader, GPT 6.2 Sol.
- **Main result.** Qwen 4 35B's Brier skill rises from 0.228 to 0.361. The trained Inkling 2 Small beats every frontier model tested on personal decisions and all but Astra 6.3 on public decisions.
- **Where it loses.** On scientific decisions, closed frontier models stay ahead by a gap the authors say they could not close. The abstract's claim of beating [[claude-opus-5-5|Claude Opus 5.5]] and Gemini 4 Neon at about 50× lower cost refers to the average over the three domains.
- **Baselines (Qwen 4 35B).** Fine-tuning on true outcomes badly hurts calibration, because the model learns to sound certain. Self-distillation helps slightly. The runner-up is direct RL on the multiple-choice questions, which involves no long-form output. All four alternative RL objectives land at 0.30–0.32 on the main metric, against 0.361 for ROR, which is trained on that same metric.
- **Domain transfer.** Training on personal or public decisions helps the other, but not science, and training on science does not help them. Training on all three lifts the average from 0.223 to 0.374; it also uses three times the compute.
- **Shorter answers.** Mean visible length falls from 692 to 293 words for Qwen and from 270 to 199 for Inkling 2 Small. One writing flag got worse: "missing reasoning" rose from 9.2% to 20.1% for Inkling 2 Small.
- **Regressions.** Inkling 2 Small gets worse on search-based forecasting benchmarks. Trained Qwen more often assumes a real scenario is fictional.
- **Limitations.** The authors state that causality is not established (the event followed the action, but the counterfactual is unknown), that actions people took may differ from those they rejected, and that a long-term human study is still needed. I found no confidence intervals or repeated training runs for the main results. Main-figure scores per model are given only as a chart, so exact frontier values are not quoted here.

## Concepts & entities

- [[calibration]] — a proper scoring rule applied to prose through a reader model.
- [[outcome-based-reward]], [[reward-modeling]] — the reward comes from real outcomes, though an LLM reader sits in between.
- [[system-one-model]] — decision models output probabilities over given options; this work answers open questions in prose.
- [[world-model]] — the authors compare consequence prediction to learning a world model.
- [[ai-research-preference-models-foster-2026]] — also predicts results before running experiments, but ranks candidates instead of forecasting outcomes.
- [[on-policy-distillation]], [[supervised-fine-tuning]] — weaker baselines here.
- [[llm-as-a-judge]] — the approach ROR is meant to replace for long-form output.
- [[ai-for-science]] — predicting experiment outcomes as one of the three domains.

## References

- [alphaXiv 2612.decision-assistants](https://www.alphaxiv.org/abs/2612.decision-assistants)
- Band et al., *Linguistic Calibration of Long-Form Generations* (ICML 2024) — source of the reader-based evaluation idea.
- Chandak et al., *Scaling Open-Ended Reasoning to Predict the Future* (2026); Damani et al., *Beyond Binary Rewards* (2026).
