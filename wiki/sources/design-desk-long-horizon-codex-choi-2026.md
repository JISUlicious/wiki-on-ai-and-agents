---
title: "Run Long Horizon Tasks with Codex (Design Desk)"
type: source
created: 2026-12-29
updated: 2026-12-29
sources:
  - run-long-horizon-tasks-with-codex-openai-2026.md
  - design-desk-repo-openai-2026.md
authors:
  - Derrick Choi
year: 2026
status: complete
importance: medium
tags:
  - 2026
  - blog
---

# Run Long Horizon Tasks with Codex (Design Desk)

**Derrick Choi** ([[openai|OpenAI]]) — [blog post](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex), 23 Feb 2026, with the [design-desk repository](https://github.com/derrickchoi-openai/design-desk).

## Summary

Choi gave Codex an empty repository and a specification for a browser design tool. GPT-5.3-Codex at "Extra High" reasoning ran for about 25 hours without interruption, used about 13M tokens and wrote about 30,000 lines. The post attributes the result to the working files around the agent, not to one clever prompt.

## The prompt files

*Originals checked*, except the short kickoff message, which the post shows only as an image.

| File | Role |
|---|---|
| [prompt.md](https://github.com/derrickchoi-openai/design-desk/blob/main/docs/prompt.md) | 1,174 words: goals, hard requirements, deliverables, features A–K, and a required order of plan, scaffold, implement |
| `plans.md` | Written by the agent on request: at least 14 milestones, each with acceptance criteria and verification commands |
| [implement.md](https://github.com/derrickchoi-openai/design-desk/blob/main/docs/implement.md) | About 380 words: do not stop to ask, fix failures before moving on, and a list of completion criteria |
| `documentation.md` | Running status and decision log |

## Key points

- **Done is defined by checks.** Tests, lint and type checks must pass, and named features must work, before the agent may stop.
- **Bugs become tests.** The runbook asks for a failing test first, then the fix.
- **State lives in files**, so the agent can re-read the goal and the plan during a long run. Compare [[context-engineering]].

## Limitations

- The author calls it an experiment and says the result was not perfect or production-ready.
- Cost is not given, and there is no comparison run without the files.

## Concepts & entities

- [[one-shot-prompt-claims]] — the detailed-specification end of the range.
- [[plan-execute-verify-loop]] · [[coding-agent]] · [[codex-cli]] · [[agentic-harness-engineering]]

## References

- [Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex)
- [derrickchoi-openai/design-desk](https://github.com/derrickchoi-openai/design-desk)
