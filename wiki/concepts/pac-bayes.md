---
title: PAC-Bayes Bounds
type: concept
created: 2026-11-19
updated: 2026-11-19
sources:
  - pac-bayes-guarantees-llm-judges-lamb-2026.md
status: draft
importance: low
---

# PAC-Bayes Bounds

A family of generalisation bounds. They limit a model's true risk by its training risk plus a complexity term. In the compression-based form, the complexity term is the model's description length in bits, so a smaller model gets a tighter bound.

## In this wiki

- [[pac-bayes-guarantees-llm-judges-lamb-2026]] certifies safety judges this way. It trains a small [[lora|LoRA]]-family adaptor, then [[quantization|quantises]] and compresses it, and uses the same labelled data for training and certification. Standard LoRA adaptors are too large and give vacuous bounds. The certificate only holds for one fixed generator. See also [[llm-as-a-judge]] and [[guardrailing]].

## References

- [[pac-bayes-guarantees-llm-judges-lamb-2026]]
