---
title: AI Safety
type: concept
created: 2026-09-29
updated: 2026-12-23
sources:
  - darwin-godel-machine-zhang-2025.md
  - hyperagents-zhang-2026.md
  - neuron-explorer-reactions-2026-10.md
  - agentic-backdoors-via-pretraining-poisoning-hu-2026.md
  - a-heart-means-recursion-tartaglini-2026.md
  - intelligence-as-a-resource-krier-2026.md
  - ai-agents-can-self-govern-paglieri-2026.md
  - trusting-trust-revisited-poisoned-benchmarks-roesner-2026.md
  - mind-and-moral-status-attribution-llms-metzgar-2026.md
status: draft
importance: medium
---

# AI Safety

**AI safety** is the umbrella field concerned with keeping AI systems from causing unintended or harmful outcomes, whether through misspecified objectives, unsafe behaviour during learning, misuse, or loss of human oversight. An early ML-focused agenda, *Concrete Problems in AI Safety* ([[dario-amodei|Amodei]], [[chris-olah|Olah]], [[paul-christiano|Christiano]] et al., 2016), framed "accidents" as five research problems: avoiding side effects, avoiding [[reward-hacking]], scalable supervision, safe exploration, and distributional shift. This page is a hub. The wiki holds the substance on the narrower pages linked below.

## Map of the wiki's safety pages

| Area | Pages |
|---|---|
| Objective misspecification | [[reward-hacking]] · [[sycophancy]] · [[reward-modeling]] |
| Training-time alignment | [[rlhf]] · [[constitutional-ai]] · [[rlaif]] · [[dpo]] · [[institutional-alignment]] |
| Agentic failure | [[agentic-misalignment]] · [[prompt-injection]] · [[indirect-prompt-injection]] |
| Evaluation and probing | [[red-teaming]] · [[agent-evaluation]] |
| Runtime control | [[guardrailing]] · [[steering]] · [[representation-engineering]] |
| Understanding models | [[mechanistic-interpretability]] · [[sparse-autoencoder]] |
| Deployment and compression | [[quantization-safety]] · [[quantization-conditioned-backdoor]] |
| Misuse | [[ai-enabled-cyber-operations]] · [[influence-operations]] · [[illicit-distillation]] |

## Self-improving systems

Both pages that link here are about [[self-improving-agent|self-improving agents]]. In the [[darwin-godel-machine]] ([[darwin-godel-machine-zhang-2025]]), all execution is sandboxed with time limits and the self-modification domain is deliberately narrow. The archive gives a traceable lineage of every modification for human review. The paper flags that a self-improvement loop optimized against benchmarks that miss safety properties "could amplify misalignment over successive generations", and suggests [[constitutional-ai]]-style invariants as a future direction. [[hyperagents-zhang-2026|HyperAgents]] makes even the meta-modification procedure editable, and it discusses sandboxing, human oversight and what safety means for self-accelerating systems.

## Related

- [[center-for-ai-safety]] · [[dan-hendrycks]] · [[anthropic]] · [[jan-leike]] · [[paul-christiano]]
- [[self-improving-agent]] · [[darwin-godel-machine]] · [[godel-machine]]

## References

- Amodei et al., "Concrete Problems in AI Safety" — [arXiv:1606.06565](https://arxiv.org/abs/1606.06565)
- [[darwin-godel-machine-zhang-2025]] · [[hyperagents-zhang-2026]] · [[agentic-misalignment-lynch-2025]] · [[red-teaming-ganguli-2022]]

## Related 2026 sources

- [[divide-consult-conquer-capability-laundering-russinovich-2026]] — Microsoft: an unaligned orchestrator composes harmful capability from individually permitted frontier-model answers
- [[evil-qwen]] — two MLP neurons pushed at inference cut Qwen3.5-4B refusals from 90% to 8% (replication); no fine-tuning, survives 4-bit
- [[understanding-ai-from-the-inside-mi-safety-barez-2026]] argues mechanistic interpretability is one layer of defence in depth, not a standalone safety guarantee.
- [[intelligence-as-a-resource-krier-2026]] — Krier essay: revives Drexler's CAIS / agoric open systems; intelligence as a resource delivered as task-bounded services, not a singleton agent
- [[ai-agents-can-self-govern-paglieri-2026]] — Follow-up swarm study: with monitoring, sanctioning and retraction tools, 100 agents retract every hack and expel every offender
- [[trusting-trust-revisited-poisoned-benchmarks-roesner-2026]] — Poisoned self-evaluation benchmarks contaminate self-modifying coding agents (Hyperagents, SICA, DGM); contamination often persists through clean evolution
- [[mind-and-moral-status-attribution-llms-metzgar-2026]] — models give robots the lowest moral-patient score (0.37) but themselves a high one (0.88).

## Newer evidence (2026-11-10 sweep)

- Poisoning 0.1% of pretraining data plants an agent backdoor that survives clean SFT, DPO and RL, and success grows with scale. ([[agentic-backdoors-via-pretraining-poisoning-hu-2026]])
- An irrelevant symbol in an image can steer a VLM's behavior while its reasoning trace does not report it. ([[a-heart-means-recursion-tartaglini-2026]])
