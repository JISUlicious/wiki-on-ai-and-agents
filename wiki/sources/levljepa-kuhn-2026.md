---
title: "LeVLJEPA: End-to-End Vision-Language Pretraining Without Negatives"
type: source
created: 2026-12-06
updated: 2026-12-06
sources:
  - levljepa-kuhn-2026.md
status: complete
importance: medium
arxiv_id: "2607.00784"
year: 2026
authors:
  - Lukas Kuhn
  - Giuseppe Serra
  - [[randall-balestriero]]
  - Florian Buettner
introduces:
  - [[levljepa]]
tags:
  - 2026
  - paper
---

# LeVLJEPA (Kuhn et al., 2026)

**Source**: `sources/levljepa-kuhn-2026.md`. [arXiv:2607.00784](https://arxiv.org/abs/2607.00784), v1 dated 2026-07-01.
**Authors**: Lukas Kuhn, Giuseppe Serra, [[randall-balestriero|Randall Balestriero]] and Florian Buettner, with Balestriero and Buettner as joint last authors. Affiliations are DKFZ, the German Cancer Consortium, Goethe University Frankfurt and Brown.

## Summary

Vision-language pretraining in the style of [[clip|CLIP]] and SigLIP is contrastive. It needs negatives and a temperature, and it improves with very large batches. It also supervises only the pooled embedding. LeVLJEPA claims to be the **first fully non-contrastive end-to-end vision-language pretraining** method. That claim depends on counting VL-JEPA (Chen et al., 2025) as contrastive, since VL-JEPA still trains with InfoNCE.

- **Objective.** The paper applies [[sigreg|SIGReg]] (from [[lejepa]]) to each modality. A symmetric image–text MSE plus SIGReg failed: vision effective rank fell to 3 without SIGReg, and results stayed poor with it. The working objective is **asymmetric cross-modal prediction with stop-gradient targets**:
  - L = (1−λv−λt)·[‖h_v(z_v)−sg(z_t)‖² + ‖h_t(z_t)−sg(z_v)‖²] + λv·SIGReg(Z_v) + λt·SIGReg(Z_t)
  - λv = λt = 0.01, with 4-layer MLP predictors.
- **Projector.** A projection head is needed because the final LayerNorm blocks SIGReg.
- **What it removes and keeps.** It drops negatives, the temperature and EMA teachers. It keeps stop-gradient and adds predictors, so it is "heuristic-light" rather than heuristic-free.

## Key points

- **Setup.** ViT-B/16 image encoder and GPT-2 text encoder on Datacomp-L. Only about 92M of the roughly 140M pairs were still downloadable. Each run sees 819M samples at batch 4096, about 256 H100 GPU-hours.
- **Zero-shot: trails.** ImageNet 42.45, against 50.78 for SigLIP and 47.32 for InfoNCE. Pets trails SigLIP by 17.6 points.
- **Linear probe: ties**, within about 1.5 points. ImageNet 65.42 vs 66.34 for SigLIP.
- **Wins:**
  - ImageNet-9 background robustness.
  - Linear segmentation: ADE20K 23.15 vs 20.90, COCO-Stuff 31.10 vs 29.02.
  - **Frozen VLM backbone:** VQAv2 is +2.6 (Llama 1B) and +4.8 (Qwen 1.5B) over the best contrastive backbone. POPE answers are the least yes-biased.
  - The authors call zero-shot accuracy "inversely related" to backbone quality for these encoders.
- **Batch-size invariance.** There is no batch-level term, so accuracy is flat across B = 1024–4096 on CC12M. The paper gives no numbers for this.
- **Ablation.** Both stop-gradient and SIGReg are required: full LeVLJEPA reaches 25.24 zero-shot, against 9.40 without SIGReg and 1.82 with direct MSE plus SIGReg.
- **Caveats:**
  - Only ViT-B/16 at small scale was tested.
  - The baselines used OpenCLIP defaults at batch 4096, which is small for contrastive methods.
  - The VLM probe is a light frozen bridge.
  - The authors are from the same group as LeJEPA.

## Entities mentioned

- [[levljepa]]: the model.
- [[clip]]: the contrastive baseline.
- [[randall-balestriero]]: author.

## Concepts discussed

- [[sigreg]]: per-modality anti-collapse.
- [[jepa]]: extended to cross-modal prediction.

## Notable quotes

> zero-shot accuracy is "not merely uninformative of backbone quality but inversely related" (§6.2)

## References

_Original source: `sources/levljepa-kuhn-2026.md`_
