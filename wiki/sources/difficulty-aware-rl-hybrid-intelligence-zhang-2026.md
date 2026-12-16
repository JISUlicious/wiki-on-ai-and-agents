---
title: "Help Is Not Always a Cost: Difficulty-Aware RL for Efficient Hybrid Intelligence"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - difficulty-aware-rl-hybrid-intelligence-zhang-2026.md
arxiv_id: "2612.01473"
year: 2026
authors:
  - Hanning Zhang
  - Huizi Mao
  - Shizhe Diao
  - Jindong Jiang
  - Hao Zhang
  - Zhen Dong
  - et al. (incl. Song Han, Pavlo Molchanov)
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Help Is Not Always a Cost: Difficulty-Aware RL for Efficient Hybrid Intelligence

**Hanning Zhang et al.** ([[uc-santa-barbara|UC Santa Barbara]], [[nvidia|NVIDIA]]) — [arXiv:2612.01473](https://arxiv.org/abs/2612.01473), cs.AI, 1 Dec 2026.

## Summary

A small model on a local device can handle most tasks and call a stronger cloud model only for the hard ones. To do that, it has to know where its own ability ends. Earlier RL methods for this (GAPG, DynaCollab, DA-GRPO) treat every expert call as a cost, so a call can only lower the reward. This paper argues that help is not always a cost. A correct answer reached with the expert's help on a problem the local model can't solve should earn *more* reward.

The local orchestrator is Qwen3-4B-Instruct. It can call a cloud expert as a tool at any point in its reasoning, read the answer and then write its own final answer. It is trained with [[grpo|GRPO]] alone (no SFT warm-up). The reward has one extra term. A correct rollout that used the expert gets `−α·p_solve + β·(1−p_solve)` added to its reward. Here `p_solve` is the share of no-expert rollouts in the same GRPO group that solved the problem, so difficulty is estimated online from the policy's current ability. With α = 0.25 and β = 0.5, calling the expert beats answering alone only when p_solve < β/(α+β) = 2/3. The expert's tokens are masked out of the update so the small model doesn't learn to imitate it.

## Key points

- **Delegation-aware evaluation.** Higher accuracy can come from simply calling the expert more often, so the paper compares policies at equal delegation rate *p*. The **Random bound** is a₀ + (a₁−a₀)p. The **Oracle bound** spends calls first on the problems the untrained model fails. **Budget-Oracle Efficiency (BOE)** is accuracy divided by the Oracle bound at the policy's own *p*.
- **AIME-2025** (expert GPT-OSS-20B; base 49.0%, expert alone 78.0%). The model reaches 72.3% while delegating 31.9% of problems. BOE is 1.077 and the expert-difficulty correlation is 0.758, both the best among the methods. That is 5.0 points above DA-GRPO at a similar call rate, with less than half as many calls on easy problems. Calling the expert on every problem gives 83.0%.
- **Above the Oracle bound.** Trained methods exceed the bound because RL also makes the orchestrator better on its own, and the bound is computed from the untrained model.
- **[[gpqa|GPQA]]** (expert GPT-OSS-120B). Best accuracy among the selective methods: 68.3% with 20.4% delegation.
- **Transfer to agentic tasks.** On the multi-turn Claw-Eval benchmark, never seen in training, the orchestrator scores 57.0% while escalating 10.7% of tasks (BOE 1.065). It uses fewer expert tokens than DA-GRPO.
- **Easy benchmarks.** On MATH-500 and AMC23 it stays almost entirely local.
- **Swappable expert.** Without retraining, swapping in a stronger expert raises AIME accuracy from 72.3% to 78.2% (GPT-OSS-120B) and 81.5% (GPT-5.6-Luna).

## Concepts & entities

- [[learned-orchestration]] — a small model trained to decide when to consult a larger one.
- [[edge-inference]] — the local-first setting.
- [[agentic-rl]], [[grpo]], [[outcome-based-reward]] — training method and reward shaping.
- [[tool-use]], [[function-calling]] — the expert is exposed as a tool.
- [[calibration]], [[metacognition]] — knowing where one's own ability ends.
- [[aime]], [[gpqa]] — evaluation benchmarks.
- [[nvidia]], [[uc-santa-barbara]], [[qwen]] — affiliations and base model.

## References

- [arXiv:2612.01473](https://arxiv.org/abs/2612.01473)
- Fang et al., GAPG; Zeng et al., Dynamic Collaboration; Chen et al., DA-GRPO (all 2026).
- Claw-Eval benchmark (2026); SLIME RL framework.
