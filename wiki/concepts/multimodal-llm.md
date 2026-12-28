---
title: Multimodal LLM
type: concept
created: 2026-05-13
updated: 2026-12-28
sources:
  - gpt-4-openai-2023.md
  - vit-dosovitskiy-2020.md
  - nemotron-3-5-embed-rerank-babakhin-2026.md
  - sage-interaction-omni-agentic-delegation-xu-2026.md
  - real-time-interactive-omni-intelligence-shen-2026.md
status: draft
importance: high
---

# Multimodal LLM

A multimodal LLM accepts input — and increasingly produces output — in multiple modalities: text, images, audio, video, and sometimes more (structured data, embeddings of arbitrary signals). The dominant architectural pattern combines a [[transformer-architecture|Transformer]] LM (text) with one or more modality-specific encoders that map non-text input into the model's token-embedding space.

## Image-input architecture (the common case)

1. An image encoder — typically a [[vit|ViT]]-style patch encoder, sometimes contrastively trained à la CLIP — produces a sequence of visual tokens.
2. A projection layer maps visual tokens into the LLM's embedding dimension.
3. The LLM consumes the combined sequence [text tokens, image tokens] and produces a text response.

This is the basic recipe behind LLaVA, MiniGPT-4, BLIP-2, and many open-source variants. Closed-source production systems ([[gpt-4|GPT-4V]], Claude 3+, Gemini) likely use similar shapes with proprietary refinements.

## Beyond images

- **Audio in/out**: GPT-4o (May 2024), Gemini, Claude (limited).
- **Video**: Gemini 1.5 Pro, GPT-4o, sometimes via per-frame patch encoding.
- **Native multimodal training**: Gemini was pre-trained on mixed modalities from the start rather than post-hoc attached. The trend is toward earlier and earlier fusion.

## Significance

- Removes the OCR / caption / transcript bottleneck for downstream tasks.
- Enables fundamentally new use cases: visual reasoning, document understanding, screen / computer use agents, accessibility.
- Validates the [[transformer-architecture|Transformer]] as a **general** sequence architecture, not text-specific — see [[vit-dosovitskiy-2020|ViT]] for the first major demonstration.

## References

- [[gpt-4-openai-2023]]
- [[vit-dosovitskiy-2020]]

## Related 2026 sources

- [[physics-of-multimodal-pretraining-han-2026]] — knowledge flows language→vision and understanding→generation, but generation→understanding is negligible; an asymmetric L70/U25/G5 mix beats a balanced one on all three axes
- [[nemotron-3-5-embed-rerank-babakhin-2026]] — Nemotron 3.5 Embed/Rerank (NVIDIA): open 8B/1B multimodal, multilingual embedders and reranker on Ministral 3 with bidirectional attention
- [[sage-interaction-omni-agentic-delegation-xu-2026]] — Sage-Interaction: full-duplex audio-video interaction model that emits listen/speak/delegate tokens and hands long tasks to a background agent
- [[real-time-interactive-omni-intelligence-shen-2026]] — survey arguing that broad modality coverage does not make a model interactive; it also needs evolving state and output it can stop or revise.
- [[jepa-for-generative-ai]] — filed query: a frozen JEPA encoder plus an open-weights LLM with LoRA, with the evidence and a minimal recipe
