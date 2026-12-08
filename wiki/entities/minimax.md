---
title: MiniMax
type: entity
created: 2026-09-14
updated: 2026-12-07
sources:
  - minimax-m2-series-minimax-2026.md
  - anthropic-threat-intelligence-report-september-2026.md
  - mflashkv-minimax-2026.md
  - minimax-m4-technical-report-2026.md
status: draft
importance: medium
tags:
  - org
---

# MiniMax

Chinese AI lab that ships open-weight language models. This wiki holds its [[minimax-m2-series-minimax-2026|M2 series]] and its [[minimax-sparse-attention-lai-2026|sparse-attention]] work, and the name appears on some 30 other pages, mostly as a model in comparisons.

## Named in a distillation allegation (2026)

Anthropic's September 2026 [[anthropic-threat-intelligence-report-september-2026|threat report]] says MiniMax built a proxy network through an undisclosed shell company. According to the report, the service offered access only to Anthropic and OpenAI models and none of MiniMax's own, which Anthropic reads as evidence it existed to harvest user exchanges with US frontier models for training. This is Anthropic's allegation, and MiniMax's response is not recorded here. Details and caveats are on [[illicit-distillation]].

> [!note] Draft
> Created because the name appears on many pages without an entity page. Company background, founding and model lineage are not yet filled in.

## Related

- [[illicit-distillation]] · [[minimax-m2-series-minimax-2026]] · [[minimax-sparse-attention-lai-2026]]

## References

- [[minimax-m2-series-minimax-2026]] · [[anthropic-threat-intelligence-report-september-2026]]

## M4 and MFlashKV (December 2026)

- [[minimax-m4|MiniMax-M4]] was announced on 2026-12-04: 2.74T total and 66B active parameters, a 1M-token context, and MSA2 sparse attention.
- [[mflashkv]], its companion KV-on-SSD serving system, was open-sourced on 2026-12-05 under the MIT licence. It serves the KV cache from a disaggregated SSD pool at 99.3% of all-HBM throughput ([[mflashkv-xu-2026]]).
