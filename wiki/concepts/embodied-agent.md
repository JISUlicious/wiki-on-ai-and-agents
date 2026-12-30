---
title: Embodied Agent
type: concept
created: 2026-05-21
updated: 2026-12-30
sources:
  - magma-yang-2025.md
  - lingbot-touch-heterogeneous-tactile-representation-han-2026.md
  - flex-rsi-benchmark-zhang-2026.md
  - momainf-sandbox-infrastructure-embodied-agents-xu-2026.md
  - neural-deformable-optimizer-zhou-2026.md
status: draft
importance: medium
tags: []
---

An **embodied agent** is the physical-world counterpart to a [[computer-use-agent]]: a policy that perceives via cameras / sensors and acts on a robot body or simulated environment with continuous motor commands. Vision-language-action models like [[magma]] aim to unify GUI agents and embodied agents under a single multimodal foundation policy.

- Perception: RGB(-D) cameras, proprioception, sometimes tactile / audio
- Action space: joint torques, end-effector poses, gripper open/close
- Modern instances use [[vision-language-action-model]] backbones
- [[magma]]'s [[trace-of-mark]] provides motion supervision aligned with this setting

Related: [[vision-language-action-model]], [[magma]], [[computer-use-agent]], [[trace-of-mark]]

## Related

- [[llm-agent]]

## References
- [[magma-yang-2025]]

## Related 2026 sources

- [[rl-for-real-time-vla-policies-dong-2026]] — Real-Time EXPO-FT: a fast RL edit policy corrects stale asynchronous VLA action chunks; 29/30 on real robots
- [[gavel-graph-world-models-llm-task-planning-wang-2026]] — GAVEL: a hand-specified scene-graph world model verifies and repairs LLM plans; Qwen3-8B 41.2%→91.8% on BEHAVIOR-1K
- [[lingbot-touch-heterogeneous-tactile-representation-han-2026]] — LingBot-Touch: one tactile encoder for piezoresistive, magnetic and visuotactile sensors; RL success on 12 dexterous tasks rises to 69% (vs 21% without touch)
- [[flex-rsi-benchmark-zhang-2026]] — Flex-RSI: 24 vision/robotics tasks where agents improve both solution and own harness; self-improvement works in 85% of runs, Opus 5.5 leads (91.6)
- [[momainf-sandbox-infrastructure-embodied-agents-xu-2026]] — scene generation, data, benchmarks and training under one definition of progress; the best of 11 policies reaches 54.9% on Kitchen10, simulation only.
- [[neural-deformable-optimizer-zhou-2026]] — NeDO: a learned solver for penetration-free cloth simulation, including a Franka arm folding a garment (simulation only)
