---
title: "Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - sage-interaction-omni-agentic-delegation-xu-2026.md
arxiv_id: "2612.02084"
year: 2026
authors:
  - Luxin Xu
  - Zhiqiu Zhang
  - Song Dai
  - Futing Wang
  - Yingpeng Ma
  - Yun Luo
  - et al. (incl. Limin Wang, Yu Cheng)
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation

**Luxin Xu, Zhiqiu Zhang, Song Dai, Futing Wang, Yingpeng Ma** (equal contribution), **Yun Luo** (project lead) and others, Sage-Interaction Team, Shanghai AI Lab — [arXiv:2612.02084](https://arxiv.org/abs/2612.02084), cs.AI, 1 Dec 2026. Weights: `internlm/Sage-Interaction` on Hugging Face.

## Summary

Sage-Interaction is an open **interaction model**: a full-duplex audio-video model that keeps talking with the user while handing longer tasks to a background model. It is a post-trained MiniCPM-o 4.5 (vision/audio encoders frozen; resampler, LM and TTS decoder fine-tuned). Input arrives in 1-second audio/video units; for each unit the model emits one action token: `<|listen|>`, `<|speak|>`, or `<|delegate|>` followed by a JSON request. A backend (DeepSeek-V4.1-Flash in the paper) runs search, computation or reminders asynchronously and returns a message with ID, status and summary, which the frontend folds back into the conversation.

The framing follows Thinking Machines Lab's "interaction models" (a time-aware model in micro-turns plus a separate asynchronous reasoning model) and is close to Realtime-Venus and JoyAI-VL-Interaction.

## Key points

- **Data.** 51.2k audio dialogues and 877.2k video annotation instances. Delegation data: 17.6k multi-agent role-play dialogues (user / frontend / backend agents plus reviewing agents, seeded from SGD, Taskmaster, MultiWOZ, SciQ, MATH, etc.), 8.0k environment-grounded rollouts covering delays, empty results, errors and revised requests, and 6.4k timer/reminder episodes. Duplex data covers pauses, side speech to bystanders and background speech.
- **Asymmetric objective.** Audio supervision is dense and video sparse, so they get different losses. Duplex speech uses weighted cross-entropy (listen 1, speak 5, delegate 30) plus an auxiliary 3-way action classification term. Proactive video uses focal-weighted, class-balanced loss at action positions, because listening dominates.
- **Full-duplex audio.** FD-Bench V1.5 aggregate 80.73, the best in the authors' comparison; turn-taking latency 1.29 s on FD-Bench V1.
- **Delegation.** Daily Delegation F1 80.47 vs. 67.61 (GPT-2.1-mini), 65.69 (GPT-2.1) and 63.35 (Qwen3.5-Plus); quality 4.13/5. TimeSpeak F1 85.96, second to GPT-2.1 xhigh (90.61). Time-to-speech 1.02 s vs. 0.92 s for GPT-Realtime-2.1.
- **Video.** Leads OmniVideoBench (41.1) and LVOmniBench (40.5, up from 34.3 for the MiniCPM-o 4.5 base); 21.6 mIoU on Charades and 42.3 PAUC on ProactiveVideoQA for proactive response timing. Trails Realtime-Venus slightly on WorldSense and StreamingBench.
- **Limitation.** Post-training only, so latency stays above 1 s; the authors plan end-to-end pre-training of their own omni backbone.

## Concepts & entities

- [[multimodal-llm]] — omni audio/video/text model with speech output.
- [[subagents]] · [[always-on-agent]] — a real-time frontend that delegates to a background executor.
- [[function-calling]] · [[tool-use]] — delegation emitted as a structured JSON request.
- [[supervised-fine-tuning]] — all training is SFT on synthetic multi-agent data.
- [[deepseek]] — backend executor.

## References

- [arXiv:2612.02084](https://arxiv.org/abs/2612.02084); github.com/InternLM/Sage-Interaction
- MiniCPM-o 4.5 (backbone); Thinking Machines Lab, "interaction models"; Realtime-Venus; JoyAI-VL-Interaction; Moshi; FD-Bench V1/V1.5.
