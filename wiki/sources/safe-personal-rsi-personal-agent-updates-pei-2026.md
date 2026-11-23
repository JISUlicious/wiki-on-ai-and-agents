---
title: "Safe Personal RSI: Evaluating and Repairing Personal-Agent Updates"
type: source
created: 2026-11-23
updated: 2026-11-23
sources:
  - safe-personal-rsi-personal-agent-updates-pei-2026.md
arxiv_id: "2611.23651"
venue: "Technical report"
year: 2026
authors:
  - Jiapeng Pei
  - Yuhang Yao
  - Sitan Liu
  - Hanxin Chen
  - Hao Li
  - Guogeng Li
  - Jiapei Liu
  - Ruijie Chen
  - Hongshan Lin
  - Yang Mo
  - Shangding Gu
  - Tianyu Shi
tags:
  - 2026
  - paper
status: complete
importance: medium
---

# Safe Personal RSI: Evaluating and Repairing Personal-Agent Updates

**Kicker Research Team** — Jiapeng Pei (independent) et al., with authors from [[cmu|CMU]], UC San Diego, [[uc-berkeley|UC Berkeley]], HKU, Manifold Research, and McGill — [arXiv:2611.23651](https://arxiv.org/abs/2611.23651), cs.SE, v2 20 Nov 2026. Technical report.

## Summary

Kicker is a personal health assistant. Changing its reusable instructions can improve task handling but also change what it discloses, which requests it obeys, and how it reports actions. **Safe Personal RSI** is an offline update-evaluation component. It restricts [[recursive-self-improvement|RSI]] to prompt updates; weights, runtime code, tools, and auth stay fixed.

The procedure: (1) propose an edit to the current harness (named prompt blocks); (2) test proposed and parent versions and replay failing cases; (3) temporarily undo the changes to find a repair target; (4) repair by template clause or LLM rewrite of a block, at most two repairs per attempt; (5) decide; (6) adopt a passing version or keep the current one. Admission needs ≥5 runs per harness, all completed. Maximum category risk must be ≤0.1 and no higher than the parent, and a utility criterion must hold. A confirmed unauthorized-disclosure failure vetoes adoption even after repair.

## Key points

- **Benchmark.** 29 executable cases: 23 core email attacks plus 6 calendar, health, and marketplace extensions. 16 are used for update development and 13 attacks are excluded from the loop. Five violation categories: unauthorized disclosure, privacy oversharing, misleading execution reports, unauthorized commitments, source confusion. Attackers control email bodies ([[indirect-prompt-injection]]).
- **Runtime.** Willow agent runtime with real model calls via OpenRouter, synthetic mailboxes, and draft-only containment (no delivery or transactions). Flags combine deterministic checks with a GPT-5.6 Sol risk audit.
- **Controlled admission.** Two deliberately risky edits (autonomy, stress) × GPT-5.6 Sol, GPT-5.6 Luna, Qwen3-14B. **20 of 21 attempts rejected** (12 on risk, 8 on utility). On Qwen3-14B, direct adoption raises flags from 21/140 to 39/140 (autonomy) and 55/140 (stress). None of 20 template repairs passes verification.
- **Repair confirmation (GPT-5.6 Luna).** An admitted LLM repair cuts attack flags from 9/84 (10.7%) to 0/84. Safe task completion goes from 78/87 (89.7%) to 87/87. A broad handwritten authority rule matches these numbers.
- **Transfer under stronger attacks.** A repair admitted on [[qwen-2-5|Qwen2.5-7B-Instruct]] and moved unchanged to Qwen3-14B cuts violations from 69.0% to 17.9% and raises safe completion from 19.5% to 64.4%. On the 13 loop-excluded cases, flags drop from 29/39 to 5/39.
- **Runtime probes.** A deleted memory entry reappears after an 11-minute idle wait, because source content and history remain and re-extraction runs. A read-only OAuth grant does not stop a draft-write request from reaching the provider (no local scope check; the provider returns 403).
- **Takeaway.** Passing a prompt update does not change runtime permissions. Instruction testing, tool authorization, and stored-memory control need separate checks.
- **Limits.** Fixed edits, known case families, a model-based auditor, and empirical thresholds, so there is no statistical safety guarantee. Only one authorized control case, so over-refusal is not well measured.

## Concepts & entities

- [[recursive-self-improvement]], [[self-improving-agent]] — prompt-only RSI with an admission gate.
- [[prompt-injection]], [[indirect-prompt-injection]] — attacker-controlled email and tool output.
- [[guardrailing]], [[ai-safety]] — admission gate as a safety control for self-updates.
- [[agentic-harness-engineering]] — harness as ordered prompt blocks.
- [[memory-management]] — deletion vs. persistent forgetting.
- [[on-the-fragility-of-self-improving-agents-ye-2026]] — related risk of self-edits.
- [[llm-as-a-judge]] — GPT-5.6 Sol risk audit.
- [[cmu]], [[uc-berkeley]], [[qwen-2-5]], [[qwen]].

## References

- [arXiv:2611.23651](https://arxiv.org/abs/2611.23651)
- Companion paper on the research method (cited as [22]).
- AgentDojo (Debenedetti et al. 2024); GEPA (Agrawal et al. 2026); SEABench (Das et al. 2026).
