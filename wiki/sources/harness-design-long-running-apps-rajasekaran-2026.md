---
title: "Harness Design for Long-Running Application Development"
type: source
created: 2026-12-29
updated: 2026-12-29
sources:
  - harness-design-long-running-apps-rajasekaran-2026.md
authors:
  - Prithvi Rajasekaran
year: 2026
status: complete
importance: high
tags:
  - 2026
  - blog
---

# Harness Design for Long-Running Application Development

**Prithvi Rajasekaran** ([[anthropic|Anthropic]] Labs) — [engineering post](https://www.anthropic.com/engineering/harness-design-long-running-apps), 24 Mar 2026.

## Summary

The post shows how one-sentence prompts became full applications through a three-agent harness: a **planner** that expands the sentence into a specification, a **generator** that builds, and an **evaluator** that tests the running app in a browser. It is the wiki's clearest case of a short prompt whose result depends on what sits behind it.

## The prompts

*Originals checked in the post.* One sentence asks for a 2D retro game maker and lists its main features (level editor, sprite editor, entity behaviours, test mode). Another asks for a full music workstation in the browser using the Web Audio API.

## Key points

| Run | Setup | Time | Cost |
|---|---|---|---|
| Retro game maker | Single agent, Opus 4.5 | 20 min | $9 |
| Retro game maker | Full harness, Opus 4.5 | 6 hr | $200 |
| Music workstation | Simplified harness, after the move to Opus 4.6 | 3 hr 50 min | $124.70 |

- **Same prompt, different result.** The single agent's app looked right, but its central feature did not work. The harness version was clearly better.
- **Separate the judge from the builder.** Agents grade their own work generously. Tuning a separate evaluator to be sceptical was easier than making the builder self-critical.
- **Without the planner the builder under-scoped**, starting to code before specifying.
- **Harness parts expire.** With Opus 4.6 the sprint structure could be removed. An evaluator is worth its cost only when the task is beyond what the model does reliably alone.

## Limitations

- One run per condition, judged by the author. The workstation has no single-agent comparison.
- The evaluator needed several rounds of human tuning and still missed deeper bugs.

## Concepts & entities

- [[one-shot-prompt-claims]] · [[agentic-harness-engineering]] · [[llm-as-a-judge]] · [[verifier]] · [[plan-execute-verify-loop]] · [[context-compaction]]

## References

- [anthropic.com/engineering/harness-design-long-running-apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)
