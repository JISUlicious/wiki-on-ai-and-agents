---
title: "Mind and Moral Status Attribution in Large Language Models"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - mind-and-moral-status-attribution-llms-metzgar-2026.md
arxiv_id: "2612.19509"
year: 2026
authors:
  - Rachel C. Metzgar
  - Geoff Keeling
  - Winnie Street
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Mind and Moral Status Attribution in Large Language Models

**Rachel C. Metzgar** (AE Studio; [[princeton-university|Princeton]]), **Geoff Keeling** ([[deepmind|Google DeepMind]]; University of London), **Winnie Street** ([[google|Google]], Paradigms of Intelligence; University of London) — [arXiv:2612.19509](https://arxiv.org/abs/2612.19509), cs.CL, 12 Dec 2026. Code released.

## Summary

The paper asks which entities LLMs treat as having minds, and whether that affects their moral judgments. It adapts a 2007 human survey (Gray, Gray and Wegner) in which people rated 13 characters, from a robot to God, on two dimensions: **Experience** (capacity to feel) and **Agency** (capacity to plan and act). It covers 34 open-weight instruction-tuned models from six families (2B–123B parameters, released July 2023 to late 2025).

Models reproduce the overall human arrangement of entities, but mainly through Agency. Their mind ratings predict their moral ratings. Ablating a "mind" subspace shifts both, though the causal evidence is uneven across models and fitting methods.

## Key points

- **Exp. 1, ratings.** The entity layout matches the human one better than chance in 33 of 34 models.
  - *Agency* is recovered in all 34 (mean r = 0.84).
  - *Experience* is significant in only 19 (mean r = 0.47) and correlates more strongly with human *Agency* (mean r = 0.59). Only Llama-3.3-70B separates the two axes cleanly.
  - *Departures:* models give the baby, fetus and vegetative-state patient far less Experience than people do (mean gaps −0.59, −0.51, −0.49). They give God (+0.37) and a dead woman (+0.12) more.
  - *Self:* models place "you" near adult humans (Experience 0.75, Agency 0.80). The item never says the respondent is an AI, so this may be a survey-taker persona.
- **Exp. 2, hidden states.** The prompt is only "Think about {entity}." The human layout appears in at least one layer in 29 of 34 models (mean peak ρ = 0.32). Again Agency carries it: Agency alone is significant in 34 models, Experience alone in 4. Layer tests are not corrected for multiple comparisons.
- **Exp. 3, moral ratings.** A model's own mind score correlates positively with its mean moral rating in all 34 models, significantly in 24 (mean r = 0.52). Experience predicts protection better than Agency in 33 models; Agency predicts punishment better in 29. No model shows the clean human split. The direct question "how wrong is it to harm X" tracks Experience significantly in only 3 models (human r = 0.85).
- **Exp. 4, ablation.** A two-dimensional subspace is removed at one layer while the model judges new entities. Mind judgments are compared with four controls (size, spiciness, price, loudness), giving 8 tests per model.
  - *Selectivity:* every model beats at least one control; 10 of 34 beat at least 6 of 8, and 3 beat all 8.
  - *Link to morality:* across all 34 models, mind selectivity correlates with disruption of the "protect from harm" judgment at r = 0.40 (p = .010).
  - *Dependence on method:* those figures use each model's best of three subspace fits. Averaged over the fits, r = 0.26 (p = .067). Individually, r = 0.51 for the 120-entity fit, but 0.22 and 0.14 (not significant) for the two 13-entity fits.
  - *Strength:* only 9 models use exact removal (α = 1). The other 25 use stronger settings that invert the component instead of removing it.
- **Limitations stated by the authors.** No random-direction control of matched size. Punishment was not tested under ablation. With 13 entities, only correlations above about 0.63 are reliably detectable. The human reference was read off a published figure and reflects a mostly White and Christian online sample from about 2007. Familiarity with the original survey cannot be ruled out. The paper takes no position on which attributions are correct.

> [!note] Newsletter vs paper
> The r = 0.40 is computed across **all 34 models**, each at its most mind-selective subspace fit. It is not a correlation "among the most mind-selective models"; the abstract's wording invites that reading. "10 of 34" uses a strict cut-off (at least 6 of 8 control comparisons). The "same structure under neutral prompts" is mostly the Agency axis.

## Concepts & entities

- [[mechanistic-interpretability]], [[probing]], [[residual-stream]] — representational similarity analysis plus subspace ablation.
- [[linear-representation-hypothesis]], [[representation-engineering]] — the mind plane is fitted linearly from activations; over-ablation is close to negative [[steering]].
- [[functional-emotions]], [[emotion-concepts-anthropic-2026]] — related but different: that work studies emotion concepts driving one model's own behavior, this one studies minds attributed to others.
- [[global-workspace-in-language-models-anthropic-2026]] — also ablates an internal space and sees changes in experiential language.
- [[theory-of-mind-internal-beliefs-multi-agent-kostka-2026]] — theory of mind asks *what* an agent believes; mind attribution asks *whether* it has a mind.
- [[ai-safety]] — models give the robot the lowest moral-patient score (0.37) but themselves a high one (0.88), which may matter for how agents treat each other.
- [[llama]], [[gemma]], [[qwen]], [[mistral-ai]] — four of the six model families.
- [[deepmind]], [[google]], [[princeton-university]].

## References

- [arXiv:2612.19509](https://arxiv.org/abs/2612.19509)
- Gray, Gray and Wegner, *Dimensions of Mind Perception* (2007); Sofroniew et al., emotion concepts (2026).
- Kim et al. (2026), on safety tuning, refusal and mind attribution; Arditi et al. (2024), on the refusal direction.
