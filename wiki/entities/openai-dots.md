---
title: OpenAI dots
type: entity
created: 2026-12-02
updated: 2026-12-02
sources:
  - introducing-dots-openai-2026.md
  - dots-safety-openai-2026.md
status: complete
importance: high
tags:
  - product
developer: [[openai]]
model: [[gpt-6-astra]]
release_date: 2026-09-29
---

# OpenAI dots

[[openai|OpenAI]]'s persistent agents, launched 2026-09-29. A "dot" is a named agent with its own cloud computer and its own context. Users reach dots from [[chatgpt|ChatGPT]] (desktop, web, mobile), Slack, Microsoft Teams and voice calls, with texting announced. Context carries across channels. Dots launched on [[gpt-6-astra|GPT-6 Astra]]; GPT-6.1 Terra was added on 2026-11-03, and one dot can mix models. See [[always-on-agent]].

## What "proactive" means for dots

OpenAI calls it **proactive research**: background tasks that use only read-only tools, a restriction enforced in code rather than in the prompt. Findings go into private notes on the dot, which it brings up later. No check-in cadence is published.

## Architecture (as published)

- **One cloud computer per dot.** OpenAI maintains the Linux OS and Chrome. A sandbox wraps it, and the control plane sits outside so a dot cannot switch its own checks off. Users can optionally connect their own laptop, under a local sandbox.
- **Secure sign-in** pauses the model while the user fills in the login form. Saved passwords go through an encrypted credential service.
- **Auto-review** is the action gate. It runs separately from the dot and checks each action against the user's instructions, Custom Rules and safety requirements. When it blocks an action it tells the dot why.
- **Action rules**:
  - Authorization is scoped by recipient; sharing health data needs a named recipient.
  - Purchases use cards already saved at the merchant and need approval.
  - Deleting data, running unrecognized software and granting new security-sensitive access are confirmed every time.
  - Password changes and money transfers are handed back to the user.
- **Monitoring** can pause a dot and show a warning.
- **Activity View** lists ongoing and delegated tasks.
- **Specialist dots** (enterprise pilot): dots with their own identity, credentials and IT hardware, integrated with Microsoft Agent 365.

## Data and training

No training on business-plan data by default. Personal plans have a toggle. OpenAI says it does not train directly on proactive-research activity.

## Availability

Pro and Business Premium in eligible markets, plus an admin-enabled beta for Enterprise, Edu and Healthcare. The first dot is free, and dot conversations do not count toward ChatGPT usage limits.

## Open-source imitations

- [[copilotkit-opendots-codebase-study-2026|CopilotKit/OpenDots]] copies the named-specialist model across text, Slack and in-browser voice, each with its own container. It has since been frozen and merged into OpenBot.
- diggerhq/opendots (a coordinator delegating to "topic" workers on cloud computers) and Shashankss1205/OpenDots (a Python goal-driven runtime with an opt-in heartbeat) are smaller variants ([[always-on-agent-implementations]]).

## Related

- [[claude-duet]], [[grok-bot]], [[meta-muse]]
- [[computer-use-agent]], [[prompt-injection]]

## References

- [[introducing-dots-openai-2026]]
- [[dots-safety-openai-2026]]
- [[always-on-agent-implementations]]
