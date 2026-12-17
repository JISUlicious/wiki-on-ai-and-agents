---
title: "(Don't) Trust, but (Don't) Verify: Developers' Attention to Security in AI-Generated Code"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - dont-trust-dont-verify-developer-security-attention-khalid-2026.md
arxiv_id: "2609.21020"
authors:
  - Hamza Khalid
  - Ronald E. Thompson III
  - Alejandra Sabater
  - Perucy Mussiba
  - Kelsey R. Fulton
  - Daniel Votipka
year: 2026
status: complete
importance: medium
tags:
  - 2026
  - paper
---

# (Don't) Trust, but (Don't) Verify: Developers' Attention to Security in AI-Generated Code

Hamza Khalid, Ronald E. Thompson III, Alejandra Sabater, Perucy Mussiba, Kelsey R. Fulton, Daniel Votipka (Tufts, Philips, Colorado School of Mines). [arXiv:2609.21020](https://arxiv.org/abs/2609.21020), September 2026. No venue is listed on the arXiv version.

## Summary

This remote observational study isolates the step where a developer **evaluates** AI-generated code. Participants could not tell secure suggestions from insecure ones and mostly did cursory reviews. Unlike [[do-users-write-more-insecure-code-ai-assistants-perry-2023|Perry et al. (2023)]], however, their **confidence tracked actual security**: participants with less secure code were less confident. It is a partial counter-finding for [[ai-coding-perception-gap]].

## Method

- **Participants.** 100 participants, 23 of whom also gave in-depth interviews.
- **Tasks.** Four C linked-list tasks. For each, participants could cycle through five pre-generated AI suggestions varying in security and functionality, pick one, and edit it into a final submission.
- **Design limits.** There was no live AI chat and no agent. The design deliberately removes prompting variation to study evaluation alone.
- **Measures.** Vulnerability count in final submissions was hand-reviewed. A post-study survey asked about confidence in security and about trust in AI, and regressions modelled selection and confidence.

## Key results

- **No discrimination.** Participants chose the most secure suggestions 37.7% of the time and the least secure 35.0%, a difference that is not significant.
- **Editing helps.** More edits to the chosen suggestion meant fewer vulnerabilities. Review effort fell across tasks: test runs dropped from 5.8 to 3.8.
- **Confidence was calibrated, roughly.** More vulnerabilities predicted lower confidence (OR = 0.7, p = 0.007). Participants below average in vulnerabilities said they were confident 87.2% of the time, against 65.1% for those above average. Some with vulnerable code were still confident.
- **Attitudes.** 61% agreed that AI generally improves code security, but only 39% agreed that developers using AI write more secure code. 89% intend to keep using AI.

## What it does not show

- There is no AI-vs-no-AI comparison, so it cannot speak to whether AI makes code less secure.
- The suggestions were fixed, not interactive, so the setting is neither autocomplete-in-the-loop nor an agent.
- The tasks are C memory safety only.

## Concepts & entities

- [[ai-coding-perception-gap]] · [[code-generation]] · [[false-success]]

## References

- [arXiv:2609.21020](https://arxiv.org/abs/2609.21020)
