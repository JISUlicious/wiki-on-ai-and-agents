---
title: "Asuka-Bench: Benchmarking Code Agents on Underspecified User Intent and Multi-Round Refinement"
type: source
created: 2026-12-29
updated: 2026-12-29
sources:
  - asuka-bench-underspecified-intent-wang-2026.md
authors:
  - Xin Wang
  - Liangtai Sun
  - Yaoming Zhu
  - Shuang Zhou
  - Jiaxing Liu
  - Fengjiao Chen
  - Lin Qiu
  - Xuezhi Cao
  - Xunliang Cai
  - Licheng Zhang
  - Zhendong Mao
year: 2026
arxiv_id: "2606.05920"
status: complete
importance: medium
tags:
  - 2026
  - paper
---

# Asuka-Bench: Benchmarking Code Agents on Underspecified User Intent and Multi-Round Refinement

**Xin Wang, Liangtai Sun et al.** (independent researchers; University of Science and Technology of China) — [arXiv:2606.05920](https://arxiv.org/abs/2606.05920), cs.SE, 4 Jun 2026.

## Summary

Most code benchmarks score one complete prompt against one output. Asuka-Bench starts from a vague request instead and allows up to three rounds. A code agent builds a web app, a UI agent tests it in a browser, and a simulated user turns the failures into feedback. There are 50 web tasks with 784 evaluation criteria, run on eight models in [[openhands|OpenHands]] and [[claude-code|Claude Code]].

## Key points

| Configuration | Round 1 | Round 2 | Round 3 | Projects fully complete |
|---|---|---|---|---|
| GPT-5.4, OpenHands | 56.6% | 82.1% | 90.1% | 52% |
| Claude Sonnet 4.6, Claude Code | 55.7% | 82.4% | 89.4% | 46% |
| Kimi-K2.6, OpenHands | 44.3% | 74.7% | 86.6% | 50% |

*Rounds show the cumulative weighted task pass rate (Table 1).*

- **One vague prompt is not enough.** The best configurations passed a little over half the weighted tasks in round 1. Even after round 3, only about half the projects passed every task.
- **A full specification helps the first try, but feedback helps more.** The vague first round scored 9–18 points below a single round on a clarified PRD. By round 3 every one of the six models compared had passed its PRD score, by 8.7–26.6 points. Sonnet 4.6 and GPT-5.4 both scored 68.1% on the PRD alone.
- **Repairing from feedback is a separate skill.** Kimi-K2.6 looked mediocre in round 1 and finished second in its framework.
- **Edge cases are hardest.** Showing the right elements was easier than correct behaviour, which was easier than robustness, in every configuration.

## Limitations

- Self-contained web front ends with simulated data only; 3D, real-time collaboration and live back ends are out of scope. Most viral one-prompt demos are 3D games.
- GPT-5.4 plays both the tester and the user. Agreement with a single human annotator was 93.35%.

## Concepts & entities

- [[one-shot-prompt-claims]] — the strongest controlled evidence here on one round vs several.
- [[coding-agent]] · [[code-generation]] · [[agent-evaluation]] · [[verifier]] · [[benchmark]]

## References

- [arXiv:2606.05920](https://arxiv.org/abs/2606.05920)
