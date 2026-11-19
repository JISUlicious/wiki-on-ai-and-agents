---
title: Multi-Token Prediction
type: concept
created: 2026-11-19
updated: 2026-11-19
sources:
  - next-generation-llm-architectures-survey-teng-2026.md
  - scalable-moe-training-megatron-core-yan-2026.md
  - ncp-archpreview-next-concept-prediction-shanghai-ai-lab-2026.md
status: draft
importance: medium
---

# Multi-Token Prediction

Training a model to predict several future tokens at each position, not just the next one (Gloeckle et al. 2024). One example is the auxiliary MTP module in [[deepseek-v3|DeepSeek-V3]]. The extra predictions can also serve as drafts for [[speculative-decoding]].

## In this wiki

- [[next-generation-llm-architectures-survey-teng-2026]] files it under relaxing "one token committed per pass", next to blockwise prediction, drafting and delayed commitment (Sec. 12).
- [[scalable-moe-training-megatron-core-yan-2026]] lists it among Megatron-Core's production MoE training features.
- [[ncp-archpreview-next-concept-prediction-shanghai-ai-lab-2026]] cites it as related work for next-concept prediction.

## References

- [[next-generation-llm-architectures-survey-teng-2026]]
- [[scalable-moe-training-megatron-core-yan-2026]]
- [[ncp-archpreview-next-concept-prediction-shanghai-ai-lab-2026]]
