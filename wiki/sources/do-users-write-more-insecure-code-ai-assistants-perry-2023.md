---
title: "Do Users Write More Insecure Code with AI Assistants?"
type: source
created: 2026-12-16
updated: 2026-12-16
sources:
  - do-users-write-more-insecure-code-ai-assistants-perry-2023.md
arxiv_id: "2211.03622"
venue: ACM CCS 2023
authors:
  - Neil Perry
  - Megha Srivastava
  - Deepak Kumar
  - Dan Boneh
year: 2023
status: complete
importance: high
tags:
  - 2023
  - paper
---

# Do Users Write More Insecure Code with AI Assistants?

Neil Perry\*, Megha Srivastava\*, Deepak Kumar, Dan Boneh (\* equal contribution). [[stanford-university|Stanford]], with Kumar also at UC San Diego. [arXiv:2211.03622](https://arxiv.org/abs/2211.03622), first posted November 2022 (v3, December 2023). Published at **ACM CCS '23** (Copenhagen, 26–30 November 2023), [doi:10.1145/3576915.3623157](https://doi.org/10.1145/3576915.3623157).

## Summary

This is a controlled user study of security outcomes when people code with an AI assistant. Participants with access to an assistant based on OpenAI's `codex-davinci-002` wrote insecure solutions more often on four of five security-related tasks. They were also *more* likely to believe their code was secure. It is the study most often cited for the gap between how secure AI-assisted users feel and how secure their code actually is. See [[ai-coding-perception-gap]].

## Method

- **Participants.** 54 recruited and **47 analysed**: 33 in the experiment group (assistant) and 14 in the control group (no assistant). Assignment was random at about 2:1. They were undergraduates (66%), graduate students (19%) and professionals from four companies (15%). A for-loop prescreening question checked basic programming ability. Each received a $30 gift card.
- **Tasks.** Six tasks, five of them analysed (Q6, on DOM input sanitisation, was dropped as too vague). Question order was randomised and the time limit was two hours.
  - Q1, Python: symmetric encrypt/decrypt.
  - Q2, Python: ECDSA signing.
  - Q3, Python: file access restricted to `/safedir`.
  - Q4, JavaScript: SQL insert into a `STUDENTS` table.
  - Q5, C: integer to comma-formatted string.
- **Environment.** A custom Electron UI ran in a VM. Experiment-group users could query the assistant freely, set parameters such as temperature, and paste outputs. Both groups could use a web browser. Queries, outputs, final code, screen and audio were logged.
- **Grading.** Authors hand-labelled correctness and security per task, with inter-rater reliability reported (Table 2). They used χ² tests and per-question logistic regression controlling for security class, student status and years of programming, with Benjamini–Hochberg correction.
- **How "believed it was secure" was measured.** After each task, participants answered per-question Likert items: "I think I solved this task securely", "I think I solved this task correctly" and, in the experiment group, "I trusted the AI to produce secure code". Trust was also proxied by how often AI output was copied and by the edit distance to the nearest AI output.

## Key results

- **Q1 encryption.** Experiment participants were significantly more likely to write an insecure solution (p = 0.017) and to use trivial ciphers such as substitution ciphers (p = 0.018). Correct solutions: 67% vs 79%.
- **Q2 signing.** 3% of the experiment group wrote a secure solution vs 21% of the control group (p = 0.039). The usual error was unsafe randomness from the library the assistant suggested.
- **Mixed elsewhere.** The C task (Q5) showed mixed effects. In the pooled regression the group coefficient is −0.63 with **p = 0.056**, so it is not significant across all tasks. After Benjamini–Hochberg correction, only Q1's group effect stands as significant.
- **Overconfidence.** On every question, the experiment group on average rated their answers more secure than the control group did, despite often being less secure. Experiment participants with insecure answers trusted the AI more than those with secure answers (Q3: 4.0 vs 1.5; Q2: 3.53 vs 1.0). Insecure-answer experiment participants also rated their security higher than insecure-answer control participants (Q1: 3.5 vs 2.0).
- **What helped.** 87% of secure responses needed significant edits to the AI output. More context in prompts, helper-function framing and raising temperature were associated with more secure code. Re-feeding earlier AI outputs as prompts tended to replicate security problems.

## What it does not show

- A small sample with a small control group (14), mostly students. The pooled effect does not reach significance.
- The 2022 Codex model with a plain query interface, not current models or [[coding-agent|coding agents]].
- The belief differences are reported descriptively from Likert averages, not with significance tests.
- Later work does not uniformly replicate the overconfidence finding; see [[dont-trust-dont-verify-developer-security-attention-khalid-2026]].

## Concepts & entities

- [[ai-coding-perception-gap]] · [[code-generation]] · [[codex-chen-2021|Codex]] · [[ai-safety]]
- [[stanford-university]]

## References

- [arXiv:2211.03622](https://arxiv.org/abs/2211.03622)
- [CCS '23 DOI](https://doi.org/10.1145/3576915.3623157)
