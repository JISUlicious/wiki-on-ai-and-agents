---
title: "The Winner's Curse in LLM Self-Improvement Loops: Selection Noise, Lock-in, and Acceptance Rules"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - winners-curse-self-improvement-loops-hu-2026.md
arxiv_id: "2610.09239"
year: 2026
authors:
  - Litao Hu
  - Yutong Tang
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# The Winner's Curse in LLM Self-Improvement Loops

**Litao Hu** ([[meta]]) and **Yutong Tang** ([[microsoft]]) — [arXiv:2610.09239](https://arxiv.org/abs/2610.09239), cs.AI, 7 Oct 2026. Includes a pre-registered confirmatory study; code and run records are in the arXiv ancillary files.

## Summary

Many self-improving LLM systems share one step: propose a change to an artifact (instruction, program, memory, scaffold), score it on a small evaluation set, and **keep it if it scores better**. The paper treats this as selection under measurement noise. Picking the best of several noisy estimates biases that estimate upward, which is the same effect as the breeder's equation, the optimizer's curse and the winner's curse in A/B testing. The loop's own progress log, which reports these selection-set scores, is therefore too optimistic.

The model is a Gaussian random-effects one: each candidate's measured gain = true gain + an error shared by all candidates of a generation (they face the same incumbent and items) + an individual error. It gives closed-form overstatement and a Bayes commit rule with a calibrated threshold. Reusing the same selection set across generations adds **lock-in**: the incumbent's lucky selection error enters every later comparison with a negative sign. This may make greedy acceptance more conservative while keeping an incumbent chosen partly by luck.

Experiments use Qwen models rewriting their own one-sentence instructions on TREC-50, Banking77 and GSM8K, with every candidate also scored on 600 held-out items. The study also checks [[gepa]] and MIPROv2.

## Key points

- **Most proposals after the first are harmful.** The first rewrite of a one-sentence seed often helps (75–100% of first-generation candidates on TREC). After that only 4–39% of rewrites beat their incumbent, and mean held-out effects are −0.2 to −13.5 points. Stronger proposers (Qwen2.5-14B, Qwen3.5-4B) change this little.
- **The model predicts the curse.** At n = 16 selection items, the winner's true (held-out) selection differential is only 1–51% of its measured one. Using the model's predicted ratio across nine settings and n = 8–256 gives a mean absolute error of 0.034.
- **Pre-registered result:** the final program's selection-set score exceeds held-out accuracy by **13–20 points with 16 items** and **1–5 points with 256**. Other hypotheses held only partly: held-out gains grew with the selection set on TREC but not GSM8K, and neither a calibrated Bayes gate nor select-then-confirm beat greedy acceptance over whole runs.
- **Competent starting points.** With Qwen3.5-4B, the first generation delivers 90–112% of the final gain. From a competent instruction, 16-item loops reported +12.5 and +14.1 points on TREC and Banking77 while held-out accuracy changed −2.2 and 0.0.
- **Prompt optimizers too.** With 16 validation items, GEPA's reported gain overstated the held-out gain by 26.5 points on TREC (−1.9 with 256 items); started from its own best program it reported +25.0 on both tasks for real gains of 1.6 and 4.1. MIPROv2 with 256 items gained 11.4 held-out points on TREC vs. 5.8 with 16.
- **Cheap partial fix.** Scoring the seed and final instruction on 64 items never used for selection (128 evaluations, a tenth of a 1,280-evaluation loop) removes the average bias and cuts RMSE of the reported gain from 15.5 to 5.7 points. Single estimates are still off by about 6 points; resolving gains of a few points needs a few hundred items.
- **Recommendation:** self-improvement studies should report a held-out score with its standard error next to the selection score. The tested acceptance rules (McNemar, PACE anytime-valid test, select-then-confirm, Bayes gates) are not a general fix for reused evaluation sets.
- **Limitations:** artifacts are instructions only; deterministic scoring; largest proposer 27B; no agentic or code tasks; no claims about recursive self-improvement.

## Concepts & entities

- [[harness-evolution]] — selection noise inflates the reported gains of keep-if-better loops.
- [[self-improving-agent]], [[recursive-self-improvement]] — keep-if-better loops whose reported progress this audits.
- [[prompt-optimization]], [[gepa]] — instruction-rewriting optimizers studied directly; see [[gepa-agrawal-2025]].
- [[dspy]] — MIPROv2 is a DSPy optimizer.
- [[benchmark-contamination]] — reuse of a small evaluation set as a form of adaptive overfitting.
- [[reward-hacking]] — related "regressional Goodhart" regime, where greedy commits drift down while every commit reports a gain.
- [[darwin-godel-machine]] — cited as using growing evaluation subsets to fight noise.
- [[gsm8k]] — one of three tasks; [[qwen]] — models used.
- [[meta]], [[microsoft]] — affiliations.

## References

- [arXiv:2610.09239](https://arxiv.org/abs/2610.09239)
- Smith and Winkler (2006), the optimizer's curse; Lee and Shen (2018), winner's curse in A/B tests; Berman and Van den Bulte (2022), adoption thresholds.
- Shawn (2026), PACE; Xu et al. (2026b), SIREN; Manheim and Garrabrant (2018), Goodhart variants.
- Agrawal et al. (2025), GEPA; Opsahl-Ong et al. (2024), MIPROv2.
