---
title: "1ShotBench: Demonstrating One-Shot Prompt Reproducibility for Autonomous Coding Agents"
type: source
created: 2026-12-29
updated: 2026-12-29
sources:
  - 1shotbench-one-shot-prompt-reproducibility-li-2026.md
  - 1shotbench-one-shot-prompt-reproducibility-li-2026.pdf
authors:
  - Neng Li
  - Yijun Ge
  - Xueguang Ma
  - Jimmy Lin
year: 2026
venue: CIKM 2026
status: complete
importance: medium
tags:
  - 2026
  - paper
---

# 1ShotBench: Demonstrating One-Shot Prompt Reproducibility for Autonomous Coding Agents

**Neng Li, Yijun Ge, Xueguang Ma, Jimmy Lin** (University of Waterloo) — CIKM 2026 demo paper, [doi:10.1145/3799682.3840271](https://doi.org/10.1145/3799682.3840271) · [PDF](https://cs.uwaterloo.ca/~jimmylin/publications/Li_etal_CIKM2026.pdf) · [code](https://github.com/castorini/1shotbench).

## Summary

The paper asks a different question from "did the agent succeed?": if several agents get the same fixed specification and no human steering, how alike are the results? It calls this **One-Shot Prompt Reproducibility (1SPR)** and splits it into workflow, resource, artifact and outcome consistency. 1ShotBench is the toolkit: it runs one product requirement document (PRD) in isolated workspaces, keeps traces and costs, and has an [[llm-as-a-judge|LLM judge]] test each app in a browser.

## Key points

- **Setup.** Three tasks around the Anserini search toolkit, eight models, one run per model and task, all in the Pi harness ([[pi-mono]]). Task-specific skills were provided. The limit was 1,800 seconds.
- **Outcomes were mostly consistent.** 22 of the 24 runs passed every functional check. The two exceptions, both on the hardest task and both cut off by the time limit, scored 80% and 60%. (The 22/24 count is read off Table 1.)
- **Resources were not.** On the two easier tasks every model scored 100%, yet cost varied more than 50× and tokens up to 10×.
- **The artifacts differed too.** Six models given the same PRD produced visibly different interfaces.

## Limitations

- One stochastic run per cell, so it does not rank models or measure run-to-run variation.
- Three tasks from one domain, one harness, and correctness judged only by an LLM; human validation is planned.
- The input is a detailed PRD, often with skills. The result does not show that a short prompt is enough.

## Concepts & entities

- [[one-shot-prompt-claims]] — why a single showcased run says little about cost or repeatability.
- [[coding-agent]] · [[agent-evaluation]] · [[harness-vs-model-attribution]] · [[agent-skills]] · [[benchmark]]

## References

- [doi:10.1145/3799682.3840271](https://doi.org/10.1145/3799682.3840271)
