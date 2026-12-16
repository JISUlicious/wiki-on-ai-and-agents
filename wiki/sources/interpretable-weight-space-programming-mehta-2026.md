---
title: "Interpretable weight-space programming builds transparent transformers and brain encoding models"
type: source
created: 2026-11-23
updated: 2026-12-16
sources:
  - interpretable-weight-space-programming-mehta-2026.md
arxiv_id: "2611.18114"
year: 2026
authors:
  - Yash Mehta
  - Chandan Singh
  - Weijia Xu
  - Richard J. Antonello
  - Adeen Flinker
  - Nima Mesgarani
  - Michael F. Bonner
  - Nebojsa Jojic
  - Jianfeng Gao
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Interpretable weight-space programming builds transparent transformers and brain encoding models

**Yash Mehta, Chandan Singh, Weijia Xu, Nebojsa Jojic, Jianfeng Gao** ([[microsoft-research|Microsoft Research]]), with co-authors from Johns Hopkins, Columbia and NYU — [arXiv:2611.18114](https://arxiv.org/abs/2611.18114), cs.CE, 13 Nov 2026.

## Summary

The paper introduces **interpretable weight-space programming (iWSP)**: a coding agent writes a model's weights and features directly in code, with no gradient training, optimizers, fitting loops or pretrained weights. A fixed evaluator returns one metric per iteration and the agent revises. The prompt asks for human-understandable structure, and a separate auditing agent checks every saved model for training, rule violations and uninterpretable edits.

**Relation to existing pages.** This is the same core idea as [[weight-space-programming]], from a different group. The paper cites [[weight-space-programming-takehi-2026|Takehi et al. (MIT CSAIL)]] as the origin of weight-space programming (ref. 51) and describes its own approach as "similar". What it adds is an interpretability requirement: audits, a check that weights don't change when task data is altered, and a **text-bottleneck test** (describe the model in ≤200 words; a fresh session rebuilds it from that text alone). It also moves WSP from ML tasks to scientific modelling (brain encoding). [[weight-space-programming-doesnt-need-transformers-ok-2026|Ok and Lee (POSTECH)]] is a separate follow-up that asks which architecture WSP should use; this paper keeps a GPT-style transformer for the algorithmic/NLP tasks.

## Key points

- **Algorithmic/NLP setup.** 17 tasks (13 algorithmic, e.g. multiplication, sorting, edit distance, GCD; 4 NLP: TREC, SST-2, MRPC, SNLI). Starting point: a 3-layer, width-64 GPT-style transformer. Two runs per task with each of [[claude-opus-5-5|Claude Opus 5.5]], [[claude-sonnet-5-5|Sonnet 5.5]] and Haiku 5.5 in a restricted [[claude-code|Claude Code]] session, about 1,340 iterations per LLM.
- **Results.** All 26 Opus runs on algorithmic tasks reach 100% on visible and hidden sets (hidden = 2,000 new examples). Respectable accuracy on 3 of 4 NLP tasks; paraphrase (MRPC) stays below its majority baseline.
- **Accurate first, then compress.** Algorithmic runs hit 99% within the first tenth of iterations, then shrink from about 3,400 to about 200 parameters. Median smallest 100%-accurate model: 166 parameters (Opus), 41,600 (Sonnet), 100,000 (Haiku).
- **Known algorithms in weights.** GCD uses the subtractive Euclidean algorithm as one block of three ReLU units repeated 1,000 times. The best sentiment model uses 1,515 hand-written word patterns plus an attention-based negator.
- **Text bottleneck.** All 13 rebuilt algorithmic models (2 seeds) reach 100% hidden accuracy; NLP rebuilds lose about 1.4 points. Rebuilt models have 1.74× the original's parameters (geometric mean) vs. 2,043× for a no-description control.
- **Visual cortex.** Search on LAION-fMRI (5 subjects, 25,052 images; Gemini 4 Carbon agent, 600 iterations) yields an 865-line program with 9,996 features from 14 computations (Gabor energy, surface geometry, colour contrast, contour curvature, ...). Zero-shot on NSD it beats all 7 interpretable baselines in every subject: 0.443 vs. 0.400 (early) and 0.317 vs. 0.256 (ventral). It matches AlexNet in early cortex but trails in ventral (0.391).
- **Language fMRI confound.** With Claude Opus 4.7, performance jumped from 0.067 to 0.104 in one step when the agent added story-position features. Position alone reached about 0.090, above GPT-2 XL (0.079). The cause is a scan-edge signal (high at start, low at end) in all three subjects. The authors suggest trimming about 40 TRs from each scan end.
- **Auditory ECoG.** 166 electrodes, one patient, 902 iterations. On the grid electrodes iWSP reaches 0.074 vs. 0.082 for Whisper. Over all electrodes it is 0.065 vs. 0.070, but it adds unique variance: Whisper + iWSP gives 0.075, improving 126 of 166 electrodes.
- **Cost.** About $17,500 at API list prices in total, including exploratory runs.

## Limits

- 100% on the eval set does not guarantee correct outputs on all inputs; the GCD test covers only 3-digit inputs.
- No-training rules are enforced by audit after the run, not by the harness. The language-fMRI and ECoG searches were not sandboxed.
- NLP models are crude rule systems; the black-box baselines still win on ventral visual cortex and speech ECoG.

## Concepts & entities

- [[weight-space-programming]] — the parent idea; iWSP adds interpretability audits and a rebuild test.
- [[mechanistic-interpretability]] — the paper positions iWSP as building models that are interpretable by construction instead of explained afterwards.
- [[ai-for-science]] — the brain-encoding experiments, including finding a dataset confound.
- [[claude-opus-5-5]], [[claude-sonnet-5-5]], [[claude-code]] — agents and harness.
- [[gpt-2]] — GPT-2 XL is the black-box language-fMRI baseline.
- [[microsoft-research]] — lead affiliation.

## References

- [arXiv:2611.18114](https://arxiv.org/abs/2611.18114)
- Code: github.com/csinva/weight-space-programming-autoresearch
- [[weight-space-programming-takehi-2026]] — origin of weight-space programming (cited as ref. 51).
- [[weight-space-programming-doesnt-need-transformers-ok-2026]] — parallel follow-up on architectures.

## Related 2026 sources

- [[language-models-rewrite-own-weights-fan-2026]] — Self-rewriting: Qwen3.5-27B edits its own weight matrices by reasoning, with no gradients
