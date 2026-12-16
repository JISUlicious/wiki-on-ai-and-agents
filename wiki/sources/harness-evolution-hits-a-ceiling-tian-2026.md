---
title: "Harness Evolution Hits a Ceiling: When Weight Training Should Begin"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - harness-evolution-hits-a-ceiling-tian-2026.md
arxiv_id: "2610.11655"
year: 2026
authors:
  - Yuan Tian
  - Bing Hu
  - Hao Wang
  - Binghang Lu
  - Fang Wu
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Harness Evolution Hits a Ceiling: When Weight Training Should Begin

**Yuan Tian, Bing Hu et al.** (independent researchers; [[uc-berkeley|UC Berkeley]], [[purdue-university|Purdue]], [[stanford-university|Stanford]]) — [arXiv:2610.11655](https://arxiv.org/abs/2610.11655), cs.AI, 8 Oct 2026. Preprint, under review.

## Summary

There are two ways to improve a long-horizon agent: evolve the harness around a frozen model, or train the weights. This paper uses failure analysis to decide which to use. Each failed trajectory is labelled by the **first failure signal that fires**:

- **F1 evidence:** unbacked claims in the plan.
- **F2 harness friction:** the harness's own interventions block the agent.
- **F3 execution control:** loops or an exhausted step budget.
- **F4 planning capacity:** a plan is delivered but it is poor.

The claim is that harness evolution removes the process failures (F2, F3). The behavior it instils can then be trained into the weights, and the content failures (F4) are what weight training is for.

The main benchmark is DeepPlanning, a travel-planning benchmark with programmatic scoring. It has 48 development tasks and 72 held-out tasks that no loop ever saw. The self-evolving loop follows the style of [[agentic-harness-engineering|AHE]]: a proposal model (Kimi K3) reads an evidence package and proposes two edits per round, and a judge accepts or rejects them against a fresh anchor.

## Key points

- **Noise protocol.** The per-rollout standard deviation is 0.023, so every score is a 4-rollout mean, and differences below 0.035 count as noise. A selection-optimism bound, s·√(2 ln K), shows that single-rollout readings of 10–30 candidates overstate the winner by 0.05–0.06.
- **Harness evolution.** Held-out scores rise from 0.16 to 0.30 for Qwen3.5-4B and from 0.32 to 0.44 for Qwen3.5-9B. For 4B, held-out delivery goes from 55% to 90%, and loops (F3) fall from 64% to 37% of trajectories. F4 rises from 10% to 28% for 4B and stays at about 25% for 9B, so the loop leaves the content failures in place.
- **What carried the gain.** In ablations, the capability-granting parts (a state ledger, a distilled lessons file, invented tools) carry the gain. The enforcement parts (exit gate, checkpoint, hard blocks) are mostly within noise.
- **Why the loop stops at F4.** The evidence package the proposer reads leads with gate and checkpoint metrics and never totals the failure composition. The loop optimizes what it can see, and the cause of F4 is not in view.
- **Weight training.** [[lora|LoRA]] adapters trained on trajectories from the evolved harness add +0.13 held-out under the *seed* harness for both sizes. On 4B they stack with the evolved harness and more than double the held-out score. On 9B the adapter alone matches the full evolution line and cuts F4 from 23–28% of trajectories to 5–7%.
- **Placebo control.** An adapter trained on answer-shuffled trajectories falls 0.16–0.23 *below* the base model, so the gain comes from what the trajectories contain. Full fine-tuning on more trajectories adds about +0.04 over LoRA.
- **WebArena-Lite.** The loop transfers (+0.09 on 117 unseen tasks), but here the gain comes from what the model *sees* (two pages of history instead of one). Adapters do not add to it. So the rule applies twice: train in gains that change what the model writes, and keep the harness for gains that change what it sees.
- **Generality.** Across 9 evolution lines on 8 models from 6 families, measurements under the seed harness separate the 5 lines where the harness paid (+0.05 to +0.14) from the 3 where it paid nothing.

## Concepts & entities

- [[harness-evolution]] — where the loop stops paying off and weight training should take over.
- [[agentic-harness-engineering]] — self-evolving harness loop (AHE-style propose-verify).
- [[self-improving-agent]], [[recursive-self-improvement]] — harness self-modification and its ceiling.
- [[harnessed-agentic-rl]] — related idea: train through the deployment harness.
- [[lora]], [[supervised-fine-tuning]], [[knowledge-distillation]] — moving harness gains into weights.
- [[adas]] — earlier search over agent designs.
- [[planning]], [[llm-agent]] — long-horizon planning agents.
- [[benchmark-contamination]] — dev/held-out discipline against overfitting the harness search.

## References

- [arXiv:2610.11655](https://arxiv.org/abs/2610.11655)
- Lin et al. (2026), AHE; Zhang et al. (2026b), DeepPlanning.
- Concurrent: Harness-Zero (Ye et al., 2026), Co-Harness (Chen et al., 2026), WHALE (Kim et al., 2026).
- Zelikman et al. (2022), STaR; Hu et al. (2024), ADAS.
