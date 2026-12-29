---
title: AI Coding Perception Gap
type: concept
created: 2026-12-16
updated: 2026-12-29
sources:
  - do-users-write-more-insecure-code-ai-assistants-perry-2023.md
  - early-2025-ai-experienced-os-developer-productivity-becker-2025.md
  - dont-trust-dont-verify-developer-security-attention-khalid-2026.md
status: draft
importance: medium
tags: []
---

# AI Coding Perception Gap

The **AI coding perception gap** is the difference between how well people *think* AI coding tools help them and what is measured: security of the code they ship, or time to finish. The point for evaluation is that **user self-report is weak evidence**, in the same way an agent's own completion claim is weak evidence ([[false-success]]).

## What the evidence says

| Study | Setting | Perceived | Measured |
|---|---|---|---|
| [[do-users-write-more-insecure-code-ai-assistants-perry-2023\|Perry et al. 2023]] (CCS) | 47 people, 5 security tasks, Codex assistant vs none | AI group rated its code *more* secure | AI group less secure on 4 of 5 tasks; pooled effect p = 0.056 |
| [[early-2025-ai-experienced-os-developer-productivity-becker-2025\|Becker et al. 2025]] (METR RCT) | 16 OSS maintainers, 246 real issues, Cursor + Claude 3.5/3.7 | 20% faster (after the study) | 19% slower |
| [[dont-trust-dont-verify-developer-security-attention-khalid-2026\|Khalid et al. 2026]] | 100 people judging fixed AI suggestions for C tasks | Confidence fell as vulnerabilities rose | Couldn't pick secure suggestions (37.7% vs 35.0%) |

- **Overconfidence is not universal.** Perry finds AI users overconfident. Khalid finds confidence roughly calibrated, but discrimination poor. The two studies differ in task, interface and whether there is a no-AI control.
- **Speed perception is badly off.** The METR participants still believed they were faster after experiencing the slowdown. METR's late-2025 follow-up (agentic tools in wider use) could not produce a reliable estimate; see the follow-up section on the METR page.
- **Agents are not yet covered.** None of the three studies has users directing a [[coding-agent]] end to end. The closest agent-side evidence is about the *agent's* self-report, not the user's: [[false-success]].

## Related

- [[one-shot-prompt-claims]] — the public-demo version of the gap: how a result is described vs what was run.
- [[false-success]] · [[agent-evaluation]] · [[code-generation]] · [[coding-agent]]

## References

- [[do-users-write-more-insecure-code-ai-assistants-perry-2023]]
- [[early-2025-ai-experienced-os-developer-productivity-becker-2025]]
- [[dont-trust-dont-verify-developer-security-attention-khalid-2026]]
