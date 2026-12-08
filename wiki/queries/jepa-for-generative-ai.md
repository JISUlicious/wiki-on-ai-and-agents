---
title: "JEPA vs transformers, and using JEPA for generative AI"
type: query
created: 2026-12-06
updated: 2026-12-06
sources:
  - transformer-vaswani-2017.md
  - i-jepa-assran-2023.md
  - v-jepa-bardes-2024.md
  - v-jepa-2-assran-2025.md
  - lejepa-balestriero-2025.md
  - levljepa-kuhn-2026.md
  - levjepa-kuhn-2026.md
  - platonic-representation-hypothesis-jepas-balestriero-2026.md
  - learn-from-your-own-latents-korchinski-2026.md
  - lingbot-touch-heterogeneous-tactile-representation-han-2026.md
  - ncp-archpreview-next-concept-prediction-shanghai-ai-lab-2026.md
  - cola-continuous-latent-diffusion-language-model-guo-2026.md
tags:
  - 2026
status: complete
importance: medium
---

# JEPA vs transformers, and using JEPA for generative AI

This page files four linked questions asked on 2026-12-06:
1. Is [[jepa|JEPA]] a successor to the transformer?
2. Why does changing only the training objective matter so much?
3. Is a JEPA just an embedding model, and can it generate?
4. Is a JEPA encoder plus an open-weights LLM with LoRA the cheapest way to use it for generative AI?

## 1. JEPA is a training objective, not an architecture

The [[transformer-architecture|transformer]] is a design for the network itself. JEPA is a way of *training* a network: it sets what the network learns to predict. Every JEPA model in the wiki is built from transformers:
- vision transformers in [[i-jepa]] through [[v-jepa-2-1]];
- a BERT in the text JEPA of [[platonic-representation-hypothesis-jepas-balestriero-2026]];
- a block-causal transformer predictor in V-JEPA 2-AC.

So JEPA can't replace the transformer. What it competes with is **next-token prediction** (and pixel reconstruction and contrastive learning). The real "post-transformer" architecture candidates in the wiki are [[state-space-model|SSMs and SSM–attention hybrids]], and JEPA takes no side in that contest.

| | Transformer | JEPA |
|---|---|---|
| What it is | A network design: attention plus feed-forward layers | A training setup: predict the embedding of one view from another, plus a term that prevents collapse |
| What it competes with | Recurrent networks then; SSMs and hybrids now | Next-token prediction, MAE, contrastive learning |
| Can it generate? | Yes, through an LLM's output head | Not natively. [[v-jepa-2]]'s video QA uses Llama 3.1 8B to write answers |
| Largest scale in the wiki | Hundreds of billions of parameters | 2B parameters ([[v-jepa-2-1]]); [[levjepa]] only up to ViT-L |

**What makes JEPA special:**
- It predicts in embedding space, so it can ignore detail that can't be predicted ([[yann-lecun]]).
- **Data efficiency, in theory.** On a toy grammar, [[learn-from-your-own-latents-korchinski-2026]] proves that learning from tokens needs samples exponential in the depth of hidden structure, while latent prediction needs a constant number.
- **Cross-modal convergence.** Separately trained JEPAs on images and text converge to one embedding up to a rotation ([[platonic-representation-hypothesis]]).
- **Robot planning from video.** V-JEPA 2-AC plans pick-and-place zero-shot, succeeding 65–80% of the time against 10–15% for Octo.
- **Falling cost.** [[sigreg|SIGReg]] removes the training heuristics, and [[levjepa]] reports 5.6–20.8× fewer FLOPs than V-JEPA 2.

**Why it isn't about to take over:**
- It has no native output.
- It hasn't been shown at frontier scale, and there's no loss scaling law.
- The evidence on text is thin.
- Results depend heavily on the probe used to evaluate them.
- Almost all results come from one group of authors (see [[jepa-model-lineage]]).

**The likely path is hybrids.** [[ncp-archpreview-next-concept-prediction-shanghai-ai-lab-2026]] adds latent "next concept" prediction alongside next-token prediction in a transformer LLM. It reaches OLMo-3-7B's final loss on 51% of the tokens, though the gain shrinks after mid-training.

## 2. Why changing only the objective matters

The architecture decides what a network *can* represent; the training objective decides what it *ends up* representing.
- [[bert]] (fill in masked words) and GPT (predict the next token) are nearly the same transformer, yet one became the standard for understanding and the other for generation.
- Token or pixel prediction rewards predicting every detail, including noise, so some capacity goes to surface detail.
- JEPA's loss lets the encoder leave unpredictable detail out of the embedding. The price is the risk of collapse, so an anti-collapse term is always needed.

**How big the difference is, with everything else held as fixed as the papers allow:**

| Comparison | Result | Source |
|---|---|---|
| Predict features vs pixels, same video recipe | Kinetics-400 73.7 vs 68.6; SSv2 tie (66.2 vs 66.0) | [[v-jepa-bardes-2024]] |
| Latent prediction vs VAE/MAE on touch-sensor data | Contact error 0.90 vs 3.03 / 3.07 mm; the VAE gets worse with more data | [[lingbot-touch-heterogeneous-tactile-representation-han-2026]] |
| Text JEPA vs next-token prediction | Same vision alignment with about 42× fewer samples | [[platonic-representation-hypothesis-jepas-balestriero-2026]] |
| Next-concept prediction added to OLMo-3 | OLMo-3-7B's loss on 51% of the tokens; +2.45 downstream, +0.59 after mid-training | [[ncp-archpreview-next-concept-prediction-shanghai-ai-lab-2026]] |
| Video JEPA vs image models on motion | More than 21 points ahead on SSv2 | [[v-jepa-bardes-2024]] |

It loses elsewhere:
- V-JEPA trails DINOv2 on ImageNet, 77.4 vs 86.2.
- [[levljepa]] trails CLIP and SigLIP on zero-shot classification.
- V-JEPA's fine-tuning results are competitive but not the best.

**Why there's no JEPA product (the wiki's inference):**
- It is a component, not a product: it has no output of its own. Code and models are released for V-JEPA 2 and LeVJEPA. AMI Labs reportedly raised about $1.03B to build JEPA world models.
- Robotics, its best use case, isn't deployable yet. V-JEPA 2-AC is sensitive to camera position, accepts only image goals, and takes 16 s to plan each action.
- Frontier labs won't switch from a proven next-token recipe to one shown only up to 2B parameters.
- Its quality is hard to measure without a probe.
- Stable training without heuristics only arrived in late 2025 ([[lejepa]]).

## 3. Embedding model or generator?

A trained JEPA gives an **encoder**, like [[clip]], [[dinov2]] or a [[dual-encoder]]. It is trained by predicting embeddings, with no labels and no negatives, rather than contrastively. It also has a **predictor** that outputs future or hidden *embeddings*. That is generation in latent space, which is enough for planning ([[world-model]]).

Ways to get text or images out:
1. **JEPA encoder + an LLM.** V-JEPA 2 with Llama 3.1 8B scores 84.0 on PerceptionTest. LeVLJEPA is the best frozen backbone for small vision–language models.
2. **Embeddings + a text decoder.** A frozen DINOv2, one rotation fitted on 30k pairs, and a decoder trained only on text reach CIDEr .838 on COCO ([[platonic-representation-hypothesis-jepas-balestriero-2026]]). DINOv2 is self-supervised but not a JEPA, so this shows the principle rather than a JEPA result.
3. **The JEPA plans, a separate model renders.** This is the "hybrid world model" split. No source in the wiki wires a JEPA predictor to a renderer yet.
4. **Related: generate in latent space, then decode.** [[cola-continuous-latent-diffusion-language-model-guo-2026]] and NCP are not JEPAs, but they show that predicting latents and decoding at the end can produce text.

Training a pixel or token decoder *through* the encoder would bring back the objective JEPA avoids. So the generator is kept separate. Because the embedding drops unpredictable detail, a decoder can describe content well but not reproduce exact wording or texture (wiki inference).

## 4. JEPA encoder + open-weights LLM with LoRA

This is the [[multimodal-llm]] recipe used by LLaVA and BLIP-2, with a JEPA as the vision encoder:
- the JEPA encoder is **frozen**;
- a small MLP **projector** is trained;
- the LLM is **frozen**, with [[lora|LoRA]] added.

**Evidence:**
- **Cheapest version.** [[levljepa-kuhn-2026]] froze the encoder and the LLM (Llama 1B or Qwen 1.5B) and trained only the MLP bridge. It beat contrastive encoders by 2.6–4.8 points on VQAv2 and gave the least yes-biased answers on POPE.
- **Video at 7B scale.** In [[v-jepa-2-assran-2025]]'s controlled test (encoder frozen, Qwen2-7B, 18M pairs), the 7-test averages were:

  | Encoder | Average |
  |---|---|
  | V-JEPA 2 | **52.3** |
  | Perception Encoder | 49.1 |
  | SigLIP2 | 48.1 |
  | DINOv2 | 45.7 |

  The biggest gains were on temporal tests. V-JEPA 2 was slightly behind SigLIP2 on PerceptionTest.

**Where the resources go:**
- **Pair data for the projector, not LoRA.** JEPA embeddings are not aligned to language, so the bridge has to learn that mapping. V-JEPA 2 used 18M–88.5M pairs on 128–512 H100s.
- **Visual tokens.** At 288 tokens per frame, 32 frames is about 9,000 tokens. Pooling is the main inference-cost lever.

**Strengths and weaknesses (wiki inference):**
- Likely to help: motion, physics and fewer hallucinations.
- Likely to hurt: OCR, documents, fine detail and named concepts. A common fix is two encoders, a JEPA plus SigLIP.

This setup also throws away JEPA's predictor, the part that makes it a world model. No source in the wiki feeds predictor outputs to an LLM.

**A minimal recipe:**
1. V-JEPA 2 ViT-L as the encoder. The wiki doesn't record its licence, so check it first.
2. Stage 1: train only the projector on caption pairs.
3. Stage 2: add LoRA to the LLM and train on instruction data.
4. Pool visual tokens to keep the context short.

## Gaps

- LLM-JEPA, VL-JEPA and LeWorldModel (arXiv 2603.19312) are not ingested. They would give direct evidence on JEPA for language, on decoding embeddings only when needed, and on world models.
- The wiki has no source testing a JEPA predictor feeding an LLM, a JEPA trained on an SSM backbone, or the licence terms of released JEPA weights.

## References

- [[jepa]] · [[jepa-model-lineage]] · [[transformer-architecture]] · [[state-space-model]] · [[world-model]] · [[multimodal-llm]] · [[lora]]
- [[i-jepa-assran-2023]] · [[v-jepa-bardes-2024]] · [[v-jepa-2-assran-2025]] · [[lejepa-balestriero-2025]] · [[levljepa-kuhn-2026]] · [[levjepa-kuhn-2026]]
- [[platonic-representation-hypothesis-jepas-balestriero-2026]] · [[learn-from-your-own-latents-korchinski-2026]] · [[lingbot-touch-heterogeneous-tactile-representation-han-2026]] · [[ncp-archpreview-next-concept-prediction-shanghai-ai-lab-2026]] · [[cola-continuous-latent-diffusion-language-model-guo-2026]]
