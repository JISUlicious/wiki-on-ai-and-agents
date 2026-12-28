---
title: "Language Model Harnesses can be Compositional Generalizers"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - harnesses-compositional-generalizers-zhang-2026.md
arxiv_id: "2611.28298"
year: 2026
authors:
  - Alex L. Zhang
  - Souradip Chakraborty
  - [[omar-khattab]]
tags:
  - 2026
  - paper
status: complete
importance: high
---

# Language Model Harnesses can be Compositional Generalizers

**Alex L. Zhang, Souradip Chakraborty, [[omar-khattab|Omar Khattab]]** ([[mit|MIT]] CSAIL) — [arXiv:2611.28298](https://arxiv.org/abs/2611.28298), cs.CL, 20 Nov 2026. Code: github.com/alexzhang13/harness-cg.

## Summary

"Trajectory-as-a-prompt" harnesses derived from [[react|ReAct]] feed the whole growing agent history to a root LM, so the network itself must generalize to ever longer, out-of-distribution prompts ([[context-rot]]). The paper argues for neurosymbolic harnesses that externalize context and manage it in code, so that every individual LM call sees an input that is **locally in-distribution (LID)** even when the overall task is new. Training *around* such a harness can then give [[compositional-generalization]]: the root learns a decomposition, and sub-calls reuse capabilities the model already has.

The main vehicle is the Recursive Language Model (RLM) harness: context offloaded into a REPL, [[programmatic-tool-calling]], and recursive sub-LM calls. Under RL post-training, RLMs learn decompositions that transfer across length and domain where the bare Transformer does not.

## Key points

- **Three harness abstractions** that control what each call sees: context offloading (model sees only slices), programmatic tool calling (tools and sub-agents as functions in code), and sub-agent calling (fresh contexts). Compared harnesses: base Transformer, LM + REPL, [[codeact|CodeAct]], [[pi-mono|Pi]], and RLM.
- **Length generalization.** Training only on short tasks generalizes to tasks 2–64× longer; RLM eval reward tracks train reward, the base Transformer's does not. On programmatic tasks (MRCRv2, GraphWalks) CodeAct-style code already generalizes; on OOLONG / OOLONG-Pairs, with no clean programmatic solution, only composing sub-calls works.
- **Strategy generalization.** Training on one domain transfers to novel domains with the same latent structure but different token-level description. Pi struggles on dense long-context processing.
- **RL can produce non-generalizing harness behavior.** RL on short tasks does not reliably transfer to hard long-context benchmarks that share no decomposition with training (§4.1).
- **Surrogate harness training.** Target individual LM calls inside the harness by training on easier synthetic environments with fake tools / sub-calls that reproduce what the call would see on the real task. Trained mostly on root trajectories.
- **RLM-27B.** Built on Qwen3.8-27B with synthetic data: +26.9% average over the same model in the RLM harness across eight long-context benchmarks (LongReason, OOLONG-Real, OBLIQ-Bench, CorpusQA, LooGLE-v2, BrowseComp-Plus, ExpertLongBench, CTC-Bench; 31K to ~456M tokens), using ~3× fewer turns and ~2× fewer tokens. Also trained Qwen3-30B-A3B; Base Transformer (+YaRN) and Pi reported as baselines; GPT-6 Astra in RLM as a frontier reference.
- **Recursion composes.** A learned solver can be called as a sub-harness, so surrogate training of tail-recursion strategies stacks on newly learned orchestration.
- Framed as support for the "Mismanaged Geniuses Hypothesis" (Zhang et al. 2026a): a suitable harness reduces the generalization burden on the network.

## Concepts & entities

- [[compositional-generalization]], [[length-generalization]] — the target properties.
- [[programmatic-tool-calling]], [[subagents]], [[codeact]], [[react]] — harness abstractions compared.
- [[context-rot]], [[long-context-llm]] — failure mode of append-only harnesses; evaluation setting.
- [[agentic-rl]], [[harnessed-agentic-rl]], [[grpo]] — RL post-training around a harness.
- [[code-as-harness]], [[agentic-harness-engineering]] — broader harness-design framing.
- [[pi-mono]], [[gpt-6-astra]], [[qwen]] — baselines and base models.
- [[omar-khattab]], [[mit]] — authors.

## References

- [arXiv:2611.28298](https://arxiv.org/abs/2611.28298)
- Zhang et al. (2026b), *Recursive Language Models*; Zhang et al. (2026a), Mismanaged Geniuses Hypothesis.
- Wang et al. (2024b), CodeAct; Bertsch et al. (2025), OOLONG; Hong et al. (2025), context rot.
