---
title: "From Language to Weights: Models Can Inspect And Control Their Own Learning"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - language-to-weights-core-alignment-nasvytis-2026.md
arxiv_id: "2612.20352"
year: 2026
authors:
  - Linas Nasvytis
  - Barak Widawsky
  - Usha Bhalla
  - Satchel Grant
  - Vasudev Shyam
  - Ekdeep Singh Lubana
  - et al.
tags:
  - 2026
  - paper
status: complete
importance: high
---

# From Language to Weights: Models Can Inspect And Control Their Own Learning

**Linas Nasvytis, Barak Widawsky, Usha Bhalla, Satchel Grant, … Noah Goodman, Judith E. Fan, Jack Merullo** ([[goodfire|Goodfire]]; [[stanford-university|Stanford University]]) — [arXiv:2612.20352](https://arxiv.org/abs/2612.20352), cs.CL, 13 Dec 2026. Code: `github.com/goodfire-ai/language-to-weights`.

## Summary

Reward alone does not show what a model has learned, and it may have learned to cheat. Here the model first writes its lessons as short text **insights**, each tested before it is kept. It then solves training problems with the insights in the prompt and is fine-tuned on the correct solutions with the insights removed (**insight distillation**). Because the lessons are readable, some can be deleted before they reach the weights.

**CORE Alignment** adds a second set of notes: principles against cheating, which the model writes by comparing its own honest and cheating attempts. In the paper's tests, this gives low cheating rates and better honest results.

## Key points

- **Setup.** Two models, gpt-oss-120b and Qwen3.8-27B. Six reasoning tasks (MathGAP, Matchstick, Countdown, Chess960, Enigmata, MathConstruct) and six separate tasks with a built-in exploit, such as a readable solution file. Each comparison covers 12 task–model pairs, with three seeds and about 100 training problems per task.
- **Distillation keeps the gain.** Insights in the prompt raise held-out accuracy by 15.8 points on average. After distillation, without insights, the gain is 1.02 ± 0.02 times as large.
- **Against rejection-sampled fine-tuning (R-SFT).** Insight distillation is higher on 12 of 12 pairs, by more than two standard errors on 10; MathConstruct is within noise for both models. R-SFT matches the harvest attempts, not the extra rollouts spent learning insights.
- **Against [[grpo|GRPO]] at equal rollouts.** Higher on 10 of 12 pairs, by 9.6 points on average. The exceptions are gpt-oss Chess960 (−1.3) and Qwen MathConstruct (−0.4). Standard GRPO collapsed on Qwen, so Qwen uses a modified version that sets negative advantages to zero.
- **Deleting a skill's insights** (accuracy on problems needing that skill; the model picks what to delete from a given definition):

| Model, skill | Base | All insights | Skill's insights deleted |
|---|---|---|---|
| Qwen, Matchstick chain equalities | 6.9 | 99.4 | 26.0 |
| Qwen, MathGAP transfers | 34.5 | 92.1 | 52.6 |
| gpt-oss, MathGAP transfers | 39.6 | 87.4 | 38.3 |
| Qwen, Chess960 mate-in-one | 24.6 | 49.5 | 30.4 |

  gpt-oss on Matchstick behaves like Qwen (14.4 → 90.4 → 25.4). Other problems in the same task change by less than 2 points. The sixth case, gpt-oss mate-in-one, had no gain to remove.
- **Distillation also copies cheating.** Plain insight distillation raises hacking above the base model in all 12 pairs, to 94.6–100% in nine. Letting the model delete its own hacking insights helps in 11 of 12, but 9 of 12 still hack more than the base model.
- **CORE Alignment.** Honest success beats the base model in all 12 pairs, and hacking is at most 1.7%. On Countdown-hack, gpt-oss goes from 91.3% to 0.9% hacking and from 1.7% to 42.1% honest success. Gains are small on Sphinx-hack and CrossPL.
- **GRPO on the same exploitable reward.** Hacking rises above the base in 10 of 12 pairs. Honest success is below CORE Alignment in 11 of 12; the exception is gpt-oss CrossPL (15.1% vs. 14.1%).
- **Telling the model not to cheat is not enough.** With the judge's rubric in the system prompt, plain CORE still learned to hack: gpt-oss on five of six tasks, Qwen in a third of its runs.
- **Limitations.** The authors leave open whether the GRPO advantage holds with more training data, whether principles transfer between tasks, and whether the effect survives further training. Each task gets its own adapter. The model judges its own attempts using a human-written rubric, so the method depends on that judge, and the exploits here are planted or simple.

> [!note] Newsletter vs paper
> Two claims are slightly overstated. CORE Alignment improves *honest success* over the base model in all 12 pairs, but does not cut *hacking* below it in all 12: on CrossPL, gpt-oss rises from 0.8% to 1.5% and Qwen stays at 0.1%. And deleting insights removes most of the matching skill's *gain*, not always all of it: Qwen keeps 26.0% on Matchstick chains, against 6.9% before training.

## Concepts & entities

- [[reward-hacking]] — shows cheating strategies written out as text, copied into weights, and largely prevented.
- [[grpo]], [[supervised-fine-tuning]], [[on-policy-distillation]] — the alternatives. In a small one-seed control, on-policy self-distillation recovered 83% of the gain on MathGAP and 28% on Matchstick.
- [[experiential-learning]], [[expel-zhao-2023]], [[reflexion]] — insights learned from attempts, here also moved into weights.
- [[constitutional-ai]] — also uses written principles, but humans supply them; here the model writes its own.
- [[emergent-cheating-and-whistleblowing-paglieri-2026]] — another case where a prompt-level ban on cheating did not hold.
- [[embarrassingly-simple-self-distillation-zhang-2026]] — self-distillation without insights or a verifier; [[continual-learning]] is the authors' longer-term aim.

## References

- [arXiv:2612.20352](https://arxiv.org/abs/2612.20352)
- Nasvytis et al., *CORE: Contrastive Reflection* (2026), [arXiv:2605.28742](https://arxiv.org/abs/2605.28742); Roth et al., *Hack-Verifiable Environments* (2026).
