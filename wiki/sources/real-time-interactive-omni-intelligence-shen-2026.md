---
title: "Native Real-Time Interactive Omni Intelligence: A Unified Framework"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - real-time-interactive-omni-intelligence-shen-2026.md
alphaxiv_slug: "2610.real-time-interactive-omni-intelligence"
year: 2026
authors:
  - Yifan Shen
  - Zhuoqing Zhong
  - Xinzhuo Li
  - Jiateng Liu
  - Bingxuan Li
  - Wei Cao
  - et al.
tags:
  - 2026
  - survey
status: complete
importance: medium
---

# Native Real-Time Interactive Omni Intelligence: A Unified Framework

**Yifan Shen, Zhuoqing Zhong, Xinzhuo Li, Jiateng Liu, Bingxuan Li, Wei Cao** (core contributors) and others, including [[heng-ji|Heng Ji]]; corresponding author Ismini Lourentzou ([[uiuc|UIUC]], with [[cmu|CMU]], Columbia, Northeastern and others) — [alphaXiv](https://www.alphaxiv.org/abs/2610.real-time-interactive-omni-intelligence), 25 Oct 2026. No arXiv ID.

## Summary

This survey covers assistants that keep listening, watching and responding while input is still arriving. It separates two things often sold together. **Omni Intelligence** is understanding and generating across text, audio, images and video. **Omni Interactivity** is acting at the right time: when to speak, wait, stop or revise.

The central claim is an **Intelligence–Interactivity Trade-off**: adding real-time speech can weaken a model's reasoning, and answering quickly can mean speaking before the evidence is in. The authors favor **multi-rate** designs, where a fast foreground model handles the conversation and slower background processes handle reasoning, retrieval and tools. The paper runs no experiments.

## Key points

- **What counts as interactive.** Three properties: streaming input, state that updates during processing or output, and output that can be started, changed or stopped mid-interaction. Low latency or streaming output alone does not qualify.
- **Four overlapping system families:**

| Family | How it works | Main weakness |
|---|---|---|
| Cascaded | Voice detection → speech recognition → LLM → speech synthesis | Text hand-offs lose tone, hesitation and overlap |
| Speech-native full-duplex | User and model speech as parallel streams (dGSLM, Moshi) | Mostly audio only |
| Omni input-output | Shared text, image, audio and video model (Qwen-Omni) | Broad modalities do not guarantee interactivity |
| Foreground–background | Fast loop plus asynchronous reasoning and tools (DuplexOmni, MoshiRAG) | Returned results may be stale |

- **Session state.** The authors propose three layers: events (what happened and when), entities (who and what), and a **versioned task state**. A user correction creates a new task version, and late tool results are checked against it before use.
- **Capability loss.** Cited studies find that some speech-adapted models fall behind their text backbones in instruction following. Remedies include freezing the backbone (Freeze-Omni) or separating a "Thinker" from a "Talker" (Qwen3-Omni). The authors note that these studies differ in backbone, data and scale, so it is not settled which remedy works, or that loss is inevitable.
- **Evaluation.** Six dimensions: latency, timing, content, robustness, long-session quality and repair. They separate *response onset* from *useful-answer time*, because a quick "let me check" is not an answer. They also propose a correction-recovery rate and a stale-content rate.
- **Benchmark gaps.** Full-duplex tests are mostly speech-only, English and two-party. None combines overlapping speech, mid-task correction, running tools and long sessions. The authors want results reported as a Pareto frontier instead of a single score.
- **Open problems.** Cancelling or reusing background work after a correction; bounded, editable memory; deciding when to speak unprompted; several speakers with different authority; bystander privacy; and safe fallback when tools or networks fail. The outlook suggests pairing omni models with small JEV-like decision modules for latency-critical control.
- **Limitations.** No search or selection protocol is described, so coverage is the authors' choice. The benchmark coverage marks are their own judgment. Deployed products (Gemini Live, GPT-Realtime-2, SeedRealtime) are described, not tested. The multi-rate preference is argued from examples, without a controlled comparison.

## Concepts & entities

- [[multimodal-llm]] — adds the time dimension that turn-based multimodal models lack.
- [[sage-interaction-omni-agentic-delegation-xu-2026]] — a later open model that fits the foreground–background family; its delegate token and asynchronous backend are a concrete instance.
- [[always-on-agent]], [[subagents]] — persistent foreground with delegated background work.
- [[tool-use]], [[retrieval-augmented-generation]], [[memory-management]] — run during speech, so results and stored state need validity checks.
- [[system-one-model]], [[jevbench]] — the small decision modules proposed for fast control.
- [[rl-for-real-time-vla-policies-dong-2026]] — the same stale-result problem in robot control.
- [[agent-evaluation]], [[uiuc]], [[cmu]], [[heng-ji]].

## References

- [alphaXiv: 2610.real-time-interactive-omni-intelligence](https://www.alphaxiv.org/abs/2610.real-time-interactive-omni-intelligence)
- Défossez et al., *Moshi* (2024); *Qwen3-Omni* (2025); Thinking Machines Lab, interaction models (2026).
- *Full-Duplex-Bench* v1–v3; *URO-Bench*; *StreamingBench*; *OmniMMI*.
