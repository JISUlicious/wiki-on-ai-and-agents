---
title: "Project MoMaInf: Towards Scaling and Standardizing Sandbox Infrastructure for Embodied Agents"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - momainf-sandbox-infrastructure-embodied-agents-xu-2026.md
arxiv_id: "2612.35350"
year: 2026
authors:
  - Congsheng Xu
  - Haonan Wang
  - Qi Zhang
  - Zhisheng Zheng
  - Wenchao Yue
  - Mingzhe Ye
  - et al.
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Project MoMaInf: Towards Scaling and Standardizing Sandbox Infrastructure for Embodied Agents

**MoMaInf Team**, project lead **Congsheng Xu** (Sharpa Robotics; [[shanghai-jiao-tong-university|Shanghai Jiao Tong University]]), with contributors from several other universities — [arXiv:2612.35350](https://arxiv.org/abs/2612.35350), cs.RO, 21 Dec 2026. Technical report.

## Summary

MoMaInf is a simulation platform for robot-manipulation agents. It generates scenes, collects and augments demonstrations, builds benchmarks and trains policies in parallel sandboxes. Its organizing idea is **one shared definition of progress**: each task lists the physical events that mark a stage or success, and the same events annotate demonstrations, assign rewards and score policies.

The report describes two loops. The **inner loop** (reinforcement learning on a fixed task) is built and tested on one task. The **outer loop** (finding capability gaps and generating new scenes to target them) is **proposed, not run**. This is mainly a systems description with early results.

## Key points

- **Scenes.** The library holds 31,818 asset packages under 4,051 category labels. An agent builds scenes from measured rooms (Real2Sim), a generated image (Reference2Sim) or a text prompt (Prompt2Sim), then checks them with physics and rendered views.
- **Data.** Demonstrations come from VR teleoperation with haptic gloves and from agents that write control programs. Skills are extracted, recombined and moved to other robot bodies. Reasoning annotations are checked by a vision-language model.
- **AutoBench.** Coding agents turn scene relations into tasks, drawing on 40 demands in ten capability domains. Scoring uses events such as sustained contact, not just the final state. Success needs every stage, a stable end state and no violations.
- **Sandbox isolation.** Each world has its own state, clock and evaluator. Only the sandbox can reset a scene or award credit; object poses and contacts stay hidden from the agent. Vision-language-action policies and tool-using models (through [[mcp|MCP]]) share one interface.
- **Throughput** (one RTX 4090 D, fixed-response policy, so no model inference cost). Speed peaks at 64 worlds: 10.16× one world with 3.14× the GPU memory. Going to 96 worlds raises rendered frames per second from 296.0 to 327.8 but median time per episode from 186.6 s to 271.9 s.
- **Baselines on Kitchen10** (ten kitchen tasks, fixed base, 100 held-out starts per task). Eleven policies are compared after 30,000 training steps: Overall success: SageVLA-A2 54.9%, OpenWAM 44.1%, LingBot-VLA2 34.5%, GR00T N1.7 32.3%, the other seven 17.1–23.2%. By capability, SageVLA-A2 scores 37.8% on whole-body coordination and 43.8% on active perception, against 66.3% on fine manipulation.
- **Inner-loop evidence is thin.** A Qwen3.8-27B policy reaches 9.0% success over the ten tasks after supervised warm-up. Twenty [[grpo|GRPO]] updates on *Bowl to rack* raise average training success from 11.8% (updates 1–10) to 20.0% (updates 16–20). Greedy validation uses 16 starts, and success never exceeds 25.0% (4 of 16).
- **Limitations.** There is no real-robot test and no ablation showing that shared event definitions improve learning. The baseline table does not test the platform against another simulator. Three tasks use relaxed success criteria, so the overall score mixes two versions. The platform comparison (Table 1) is the authors' own assessment and gives only MoMaInf full marks in every column.

> [!note] Newsletter vs paper
> The newsletter's description is accurate for the design. It omits that the system-level self-improvement loop is a proposal ("would generate scenes and tasks"), and that the only reported training loop covers one task and 20 updates.

## Concepts & entities

- [[embodied-agent]], [[vision-language-action-model]] — the agents trained and evaluated; [[from-foundation-to-application-vla-wu-2026]] covers the model side.
- [[rl-environment-synthesis]] — a physical counterpart to generated software sandboxes; [[autoenvscaling-data-flywheel-terminal-agents-yu-2026]] is a terminal-agent version of the environment flywheel.
- [[recursive-self-improvement]], [[self-improving-agent]] — the outer loop would revise the rules that generate practice; [[flex-rsi-benchmark-zhang-2026]] measures such improvement directly.
- [[verifier]], [[outcome-based-reward]] — physical-event scoring with stage credit.
- [[grpo]], [[supervised-fine-tuning]], [[chain-of-thought]] — training recipe.
- [[code-as-policies]], [[skill-library]] — agent-written control programs become reusable skills.
- [[rl-for-real-time-vla-policies-dong-2026]] — cited for action delay; MoMaInf's benchmark avoids the issue by pausing physics during inference.

## References

- [arXiv:2612.35350](https://arxiv.org/abs/2612.35350)
- *RoboRSIBench*; *ManiSkill3*; *RoboCasa365*; *RoboTwin 2.0* (compared platforms and benchmarks).
- Liang et al., *Code as Policies* (2022).
