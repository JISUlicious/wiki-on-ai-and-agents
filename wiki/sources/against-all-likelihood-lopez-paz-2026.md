---
title: "Against All Likelihood"
type: source
created: 2026-11-23
updated: 2026-11-23
sources:
  - against-all-likelihood-lopez-paz-2026.md
arxiv_id: "2611.09385"
year: 2026
authors:
  - David Lopez-Paz
tags:
  - 2026
  - essay
status: complete
importance: medium
---

# Against All Likelihood

**David Lopez-Paz** ([[fair|FAIR]] at [[meta|Meta]]) — [arXiv:2611.09385](https://arxiv.org/abs/2611.09385), cs.AI, 6 Nov 2026. Essay; no experiments.

## Summary

Maximum likelihood is the main training objective for LLMs, but the essay argues that likelihood is **neither necessary nor sufficient for truth**. It is not necessary because rare events happen every day: lottery wins, rare diagnoses. It is not sufficient because a falsehood repeated a million times in the corpus becomes highly probable. Likelihood is a "historical metric" of the training data's correlations.

The author draws on a philosophical tradition that ties objectivity to **invariance** instead of probability: Nozick's *Invariances*, Wigner's invariance principles, Born, Weyl, Cartwright, Woodward, and the structural realism of Poincaré and Cassirer. A statement is true when it holds across the relevant transformations of the environment, not when it is probable under one distribution. "Paris is the capital of France" is probable because it is true, and we know it is true because every independent information channel agrees.

## Key points

- **Loss vs. accuracy.** Cross-entropy mixes up accuracy and confidence. A hesitant hit (−log 0.51 = 0.67 nats) and a hesitant miss (0.71) have nearly the same loss but opposite accuracy. Two misses can differ widely in loss (4.6 vs. 0.71). Deterministic labels push models to overconfidence. Noisy labels push them to hedge, because forward KL is mode-covering.
- **Interpolation, not extrapolation.** A transformer trained to zero loss on 3-digit binary addition may fail on 4 digits. Low training loss fits many functions. The cows-on-the-beach example shows "simplify and memorize" shortcuts. Likelihood-based model selection can pick the less accurate model under distribution shift.
- **Four arguments for invariance:** epistemological (invariance as a sign of objectivity), ontological (real quantities are invariant under symmetries), pragmatist (invariant relations are useful for control and prediction), and structural-realist (what survives is mechanisms and relations, not observed states).
- **Admissible transformations aren't given a priori.** Following Nozick, facts and admissible transformations are found together by a "bootstrapping" process. Invariance is a matter of degree.
- **IRM revisited.** Invariant Risk Minimization (Arjovsky, Bottou, Gulrajani, Lopez-Paz 2019) formalizes the idea as Y ⊥ E | φ(X). The essay admits the empirical evidence that IRM beats ERM was limited, since scalar labels give few bits of supervision.
- **Test-time sketch for LLMs.** Take a question q. Have the model propose environments e_i (personas, disciplines, framings, languages). Sample answers a_i ∼ P(·|e_i, q). Prompt for "what is invariant across these answers". Optionally fine-tune on (q, a). Unlike [[self-consistency]], which votes under a fixed context, this varies the context and keeps only the common core. If the answers share nothing, the model should abstain instead of hallucinating. Reasoning traces may make this work where IRM failed, because they expose the mechanism, not just a label.
- **Limits of the sketch.** Contexts from one model aren't independent sources. They can expose framing artifacts but not errors shared across the whole training corpus; those need other models, retrieval or experiment. Intersecting too many environments can leave a vacuous answer.
- **Continual learning.** [[continual-learning]] could be reframed as learning invariances across environments such as unrelated user groups, not time slices. Invariance would then decide which new data is worth learning from.
- **Counterpoint addressed.** The "scaling hypothesis" says enough data covers every environment. The reply: the world keeps producing new environments, so deployment is always partly out of distribution.

## Concepts & entities

- [[autoregressive-language-modeling]] — the maximum-likelihood next-token objective under critique.
- [[hallucination]] — framed as outputs likely under surface statistics but unsupported by fact.
- [[self-consistency]] — closest existing technique; the essay's procedure varies context instead of sampling.
- [[chain-of-thought]] — reasoning traces as privileged information that exposes mechanisms.
- [[continual-learning]] — proposed reframing via invariance.
- [[length-generalization]], [[compositional-generalization]] — the binary-addition extrapolation failure.
- [[scaling-laws]] — the scaling hypothesis is the main counterpoint.
- [[fair]], [[meta]] — affiliation.

## References

- [arXiv:2611.09385](https://arxiv.org/abs/2611.09385)
- Arjovsky, Bottou, Gulrajani, Lopez-Paz, *Invariant Risk Minimization*, arXiv:1907.02893 (2019).
- Nozick, *Invariances* (2001); Cartwright, *How the Laws of Physics Lie* (1983); Woodward, *Making Things Happen* (2003).
- Kalai et al. (2026) on hallucination; Ahuja and Mansouri (2024) on length generalization.
