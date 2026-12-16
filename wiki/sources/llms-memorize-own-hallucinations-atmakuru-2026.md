---
title: "LLMs Memorize Their Own Hallucinations During Post-Training"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - llms-memorize-own-hallucinations-atmakuru-2026.md
arxiv_id: "2611.26863"
year: 2026
authors:
  - Anirudh Atmakuru
  - Tanya Goyal
tags:
  - 2026
  - paper
status: complete
importance: high
---

# LLMs Memorize Their Own Hallucinations During Post-Training

**Anirudh Atmakuru, Tanya Goyal** (Cornell University) — [arXiv:2611.26863](https://arxiv.org/abs/2611.26863), cs.CL, 19 Nov 2026. Preprint.

## Summary

Post-training recipes for frontier models were shaped by math and code. They use [[outcome-based-reward|outcome-only rewards]] and long [[chain-of-thought]] traces with "cognitive" behaviors such as proposing hypotheses and backtracking. This paper shows a side effect on knowledge tasks. A reasoning trace for a factual question often contains false facts, for example "Mount Everest is in Arizona" before the model backtracks to Nepal. If the final answer is right, [[grpo|GRPO]] rewards the whole rollout, false facts included. The model then **memorizes its own hallucinations**.

To measure this, the authors pick one correct rollout per training question during RL and extract a false fact from it with a frontier LLM. Each fact becomes a multiple-choice probe. The **memorization score** is the probe's average recall over later checkpoints minus its recall just before the update that rewarded it. A control set (HalluSet-heldout) uses hallucinations from questions the model never trains on, which separates reward-driven memorization from general sharpening of the distribution.

## Key points

- **Setup.** Six open models: Qwen3-4B/8B/14B, Qwen3-30B-A3B, Olmo-3-7B-Think and OLMoE-1B-7B, covering dense and [[mixture-of-experts]]. Two knowledge regimes: closed-domain QuALITY (continued pre-training → SFT → RL) and open-domain TriviaQA. 3,609 training questions each; GRPO for one epoch with no KL penalty by default.
- **Headline.** Recall of reinforced self-hallucinations rises by **4.83 points** on average, versus **0.17** for held-out hallucinations with no training signal. Example: Qwen3-8B on QuALITY scores 6.14 (train) vs. 0.24 (held-out).
- **Hallucinations are common.** False facts appear in 25–55% of reasoning sentences.
- **Backtracking doesn't help.** Facts the model states and then retracts are memorized as strongly as the others; the gap is only 0.08 points. The backtracking template inherited from reasoning training gives no benefit for knowledge recall.
- **Hardest questions memorize most.** Memorization is strongest on questions with few correct rollouts. A likely reason: under GRPO's group-normalized advantage, a rare correct rollout gets a large positive advantage.
- **Less abstention.** Once a hallucination is rewarded, the probability that the model abstains on it falls by **7.23%** on average. Held-out facts show no consistent trend.
- **KL penalty barely helps.** On QuALITY, adding a KL penalty lowers memorization by only about 0.5–0.8 points (e.g., Qwen3-8B 6.14 → 5.34).
- **Caveat.** A multiple-choice probe measures whether the model recognizes the false fact, not whether it would produce it in free-form generation.

## Concepts & entities

- [[hallucination]] — a new training-time pathway, alongside the pre-training and SFT causes studied before.
- [[outcome-based-reward]] — rewards ignore the content of the reasoning trace.
- [[grpo]], [[reinforcement-learning]] — the RL setup that drives memorization.
- [[chain-of-thought]], [[large-reasoning-model]] — exploration and backtracking in reasoning traces.
- [[calibration]] — less abstention after reinforcement.
- [[reward-hacking]] — related: the reward does not see what it reinforces.
- [[qwen]], [[mixture-of-experts]] — models studied.

## References

- [arXiv:2611.26863](https://arxiv.org/abs/2611.26863)
- Kalai et al. (2025) on why language models hallucinate; Gekhman et al. (2024) on fine-tuning on unfamiliar knowledge.
- Gandhi et al. (2025) on cognitive behaviors in reasoning; Chang et al. (2024) on fact acquisition during pre-training.
