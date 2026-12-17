---
title: "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - early-2025-ai-experienced-os-developer-productivity-becker-2025.md
arxiv_id: "2507.09089"
authors:
  - Joel Becker
  - Nate Rush
  - Beth Barnes
  - David Rein
year: 2025
status: complete
importance: high
tags:
  - 2025
  - paper
---

# Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity

Joel Becker\*, Nate Rush\*, Beth Barnes, David Rein (METR). [arXiv:2507.09089](https://arxiv.org/abs/2507.09089), July 2025. Blog: [metr.org, 2025-07-10](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/).

## Summary

This is a randomized controlled trial of AI tools at the February–June 2025 frontier, run on experienced open-source developers working in their own mature repositories. **Allowing AI increased completion time by 19%.** The developers themselves had forecast a 24% *speed-up*, and **after the study still estimated a 20% speed-up**. It is the clearest measured gap between perceived and actual productivity in the wiki; see [[ai-coding-perception-gap]].

## Method

- **Participants and tasks.** 16 developers with moderate AI experience completed **246 real issues**, averaging 2.0 hours each, in well-known repositories. On average they had 5 years of prior experience in those repositories. They were paid $150/hour.
- **Randomization.** Each issue was randomly assigned to AI-allowed or AI-disallowed before work started. Screen recordings were collected.
- **Tools.** When allowed, developers mainly used [[cursor|Cursor Pro]] with [[claude-3-5-sonnet|Claude 3.5]]/3.7 Sonnet. 93% had used LLMs before, but only 44% had used Cursor. They were given subscriptions and basic training.
- **Perception measures.** There were three: developer forecasts before the study, developer estimates after it, and forecasts from economics and ML experts.

## Key results

- **Observed effect.** +19% completion time with AI (95% CI about +2% to +39%).
- **Perception.** Developers forecast −24% before, estimated −20% after, and the observed figure was +19%. Experts forecast −39% (economics) and −38% (ML).
- **Robustness.** The authors examined 21 candidate contributing factors and report the slowdown persists across outcome measures and estimators. They do not rule out experimental artifacts.
- **Quality.** AI-allowed and AI-disallowed PRs looked qualitatively similar in quality, with a small difference in post-review time. The study is about time, not code security.

## Follow-up (METR, 2026-02-24)

METR's ["We are Changing our Developer Productivity Experiment Design"](https://metr.org/blog/2026-02-24-uplift-update/) reports a second study that started in August 2025. Agentic tools such as Claude Code and Codex grew in use over that period.

- **Scale.** 57 developers (10 returning, 47 new), 143 repositories, 800+ tasks, paid $50/hour.
- **Estimates.** Returning developers −18% time (CI −38% to +9%); new developers −4% (CI −15% to +9%). Both intervals include zero.
- **METR's own verdict.** METR calls these "an unreliable signal." Developers declined to work without AI, skipped tasks, and ran agents concurrently, all of which bias the estimate. METR says it is likely a lower bound on speed-up and is redesigning the study.
- **Perception.** Self-estimated speed-up was not re-measured numerically; METR notes only that some developers self-report very high speed-ups.

This follow-up is summarised from METR's blog post, not from a paper.

## What it does not show

- One setting: experienced maintainers on large, high-standard repositories with early-2025 tools. The authors explicitly do not claim it generalises to most developers or to later tools.
- Small N (16 developers), although the analysis is at the task level.
- It measures speed only. It says nothing about security.

## Concepts & entities

- [[ai-coding-perception-gap]] · [[code-generation]] · [[coding-agent]] · [[agent-evaluation]]
- [[cursor]] · [[claude-3-5-sonnet]]

## References

- [arXiv:2507.09089](https://arxiv.org/abs/2507.09089)
- [METR blog, 2025-07-10](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- [METR uplift update, 2026-02-24](https://metr.org/blog/2026-02-24-uplift-update/)
