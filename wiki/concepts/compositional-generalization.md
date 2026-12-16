---
title: Compositional Generalization
type: concept
created: 2026-11-19
updated: 2026-12-16
sources:
  - reasoning-generalization-survey-le-2026.md
  - loop-think-generalize-2026.md
  - harnesses-compositional-generalizers-zhang-2026.md
status: draft
importance: medium
---

# Compositional Generalization

The ability to combine known pieces (facts, skills, reasoning steps) in combinations not seen during training. Alongside [[length-generalization]], it is one of the two main kinds of distribution shift used to test LLM reasoning.

## In this wiki

- [[reasoning-generalization-survey-le-2026]] treats it as a main shift type. It cites the compositionality gap (Press et al. 2023), which did not shrink with scale in the GPT-3 family, and Faith and Fate (Dziri et al. 2023).
- [[loop-think-generalize-2026]] tries to instil it with recurrent depth, doing multi-hop reasoning without [[chain-of-thought-prompting|chain of thought]]. See [[looped-transformer]].
- [[grokking]]: grokked transformers are reported to generalize out of distribution on comparison tasks but not on composition.

## References

- [[reasoning-generalization-survey-le-2026]]
- [[loop-think-generalize-2026]]
- [[harnesses-compositional-generalizers-zhang-2026]] — Neurosymbolic RLM harnesses keep each LM call locally in-distribution and learn decompositions that transfer across length and domain
