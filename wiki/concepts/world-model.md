---
title: World Model
type: concept
created: 2026-06-19
updated: 2026-12-30
sources:
  - cosmos-3-omnimodal-world-models-for-physical-ai-nvidia-2026.md
  - latent-spatial-memory-for-video-world-models-wang-2026.md
  - learn-from-your-own-latents-korchinski-2026.md
  - agentic-world-modeling-foundations-capabilities-laws-chu-2026.md
  - genie-4-new-generation-of-world-simulation-deepmind-2026.md
  - platonic-representation-hypothesis-jepas-balestriero-2026.md
  - v-jepa-2-assran-2025.md
  - v-jepa-2-1-mur-labadia-2026.md
  - levjepa-kuhn-2026.md
  - video-models-are-in-context-learners-hochlehnert-2026.md
  - neural-deformable-optimizer-zhou-2026.md
status: draft
importance: medium
tags:
  - 2026
---

# World Model

A **world model** is a learned internal model of an environment's dynamics — it predicts how the world (or a latent abstraction of it) evolves under actions, so an agent can simulate, plan, and act rather than merely react. The defining shift from token prediction is **predicting representations / future states** instead of surface symbols; this connects world models to [[latent-reasoning|latent reasoning]] and to the JEPA/data2vec line of self-supervised learning.

> [!note] Not always learned
> [[gavel-graph-world-models-llm-task-planning-wang-2026|GAVEL]] (2026) gets large planning gains from a world model whose transition rules are **hand-written**; only its beliefs about where unseen objects are get updated. Explicit, symbolic world models around an LLM are a working alternative to learned ones.

## Strands in this wiki

- **Physical AI / robotics** — [[cosmos-3-omnimodal-world-models-for-physical-ai-nvidia-2026|Cosmos 3]] (NVIDIA): an *omnimodal* world model unifying perception, reasoning, simulation, and action generation for robot policies.
- **Video world models** — [[latent-spatial-memory-for-video-world-models-wang-2026|Mirage]]: a video world model with a **latent spatial memory** for 3D-consistent generation at far lower GPU cost than RGB-memory baselines.
- **Theory of latent prediction** — [[learn-from-your-own-latents-korchinski-2026]]: a sample-complexity argument for *why* predicting your own latents (JEPA-style) is exponentially more data-efficient than token prediction.
- **Representation theory, with a caveat** — [[platonic-representation-hypothesis-jepas-balestriero-2026]] proves that [[jepa|JEPAs]] trained on different modalities converge to one representation up to a rotation (see [[platonic-representation-hypothesis]]). Its analysis uses an identity predictor, so it explicitly does **not** cover the action-conditioned JEPAs used as world models.
- **Real-time interactive pixel world models**: DeepMind's [[genie-3|Genie 3]] (2025) and [[genie-4|Genie 4]] (2026) generate photorealistic worlds frame by frame, which users navigate and edit with text. Genie 4 adds native audio and dialogue. A Gemini agent steers it in the loop, which DeepMind calls a step toward **hybrid world models**: language or code models plan, and a pixel model renders. See [[genie-4-new-generation-of-world-simulation-deepmind-2026]]. There are no published metrics.
- **Agentic world modeling** — [[agentic-world-modeling-foundations-capabilities-laws-chu-2026]]: foundations/capabilities/laws for world models built for agents.

## Why it matters

World models are the bridge between language agents and **embodied / physical AI**: an agent that can predict the consequences of actions in a learned model can plan over long horizons and transfer across tasks. The 2026 trend is toward **latent** world models (predict compact state, not pixels/tokens), which are cheaper and expose compositional structure directly.

## Related

- [[latent-reasoning]] — reasoning in continuous latent space; world models predict latent *states*.
- [[memory-management]] — Mirage's "latent spatial memory" is a world-model-specific memory substrate.
- [[scaling-laws]] — latent-prediction objectives change the data-efficiency frontier.
- [[jepa]] — LeCun's joint-embedding predictive architecture, the latent-prediction family behind several world-model proposals.

## References

- [[cosmos-3-omnimodal-world-models-for-physical-ai-nvidia-2026]] · [[latent-spatial-memory-for-video-world-models-wang-2026]] · [[learn-from-your-own-latents-korchinski-2026]] · [[agentic-world-modeling-foundations-capabilities-laws-chu-2026]]

## Related 2026 sources

- [[v-jepa-2-assran-2025]] / [[v-jepa-2-1-mur-labadia-2026]] — the strongest JEPA world-model evidence in the wiki. V-JEPA 2-AC learns an action-conditioned latent predictor from under 62 hours of unlabeled robot video and plans by CEM+MPC (16 s per action). It reaches 65–80% zero-shot pick-and-place, against 10–15% for Octo. V-JEPA 2.1 lifts grasp success to 80% and makes navigation planning 10× faster than NWM. [[levjepa-kuhn-2026]] builds causality into the encoder but does not test planning.
Surfaced via newsletter ingests; see [[index]].

- [[can-llm-agents-infer-world-models-menaged-2026]] — world-model inference as agentic DFA learning
- [[looped-world-models-facemind-2026]] — LoopWM: first looped-transformer world model
- [[qwen-agentworld-language-world-models-for-general-agents-qwen-2026]] — Qwen-AgentWorld: language world models for agentic environments
- [[infinite-worlds-versatile-interactions-gao-2026]] — LingBot-World 2.0: 720p/60fps sustained for a 60-minute interactive session via a causal backbone
- [[from-foundation-to-application-vla-wu-2026]] — LingBot-VLA 2.0: the embodied-policy sibling; predicts future depth and semantic features before acting
- [[masked-visual-actions-alzayer-2026]] — one video model as both forward and inverse dynamics via a pixel-space control interface
- [[robottt-context-scaling-robot-policies-jiang-2026]] — test-time training as the recurrent state; context scaling to 8K timesteps at flat latency
- [[code-world-model-coding-agent-as-world-brain-chen-2026]] — an explicitly **anti-latent** world model: the agent-code loop is the transition function and the video model the observation function. Persistence that latent designs solve with spatial memory is solved here by storing it in a program variable. Note it reports **no quantitative results at all**
- [[gavel-graph-world-models-llm-task-planning-wang-2026]] — GAVEL: a hand-specified scene-graph world model verifies and repairs LLM plans; Qwen3-8B 41.2%→91.8% on BEHAVIOR-1K

- [[genie-4-new-generation-of-world-simulation-deepmind-2026]]: Genie 4 (DeepMind, Oct 2026), a real-time world model with native audio and Gemini in the loop. Announcement only, no numbers.
- [[video-models-are-in-context-learners-hochlehnert-2026]] — Video models (Gemini Omni 1.1, Seedance 2.5) use in-context input–output examples to lower error without weight updates: a 'GPT-3 moment'
- [[neural-deformable-optimizer-zhou-2026]] — the opposite division of labour: the physics stays explicit and a [[learned-optimizer]] learns only how to solve it

## Lineage sources

- [[intelligent-agent]] — model-based agents in the classical typology
