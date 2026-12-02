---
title: Grok Bot
type: entity
created: 2026-12-02
updated: 2026-12-02
sources:
  - introducing-grok-bot-xai-2026.md
  - grok-bot-1-0-xai-2026.md
  - grok-bot-reconstructed-readme.md
status: complete
importance: high
tags:
  - product
developer: [[xai]]
release_date: 2026-08-11
---

# Grok Bot

The Grok team's always-on agent product. It is published under [[xai]], whose posts are now branded "SpaceX Super Intelligence" (SpaceXSI). The beta launched 2026-08-11 on macOS and iOS, and 1.0 shipped 2026-11-11, adding Slack, Microsoft Teams and video calls (the Bot joins the call's chat). There is no "Grok Dots" product; Grok Bot is xAI's counterpart to [[openai-dots|OpenAI dots]]. See [[always-on-agent]].

## Concept: a team of Bots

- A **chief-of-staff Bot** coordinates specialist Bots. Bots message each other and join group chats.
- A Bot can **learn a workflow by watching you do it once** and save it as a routine. No other vendor agent advertises this.
- Bots use a cloud computer that signs into apps directly, without APIs or MCP.

## What "proactive" means for Grok Bot

In the beta post, proactivity "emerges over time". In 1.0 it is a headline feature: Bots monitor projects, offer to take work on, and follow up. Neither post describes a scheduler or cadence.

## What is not published

Grok Bot is the least documented of the four vendor agents. Neither post names the model, and there is nothing on credential handling, sandboxing, action classifiers, [[prompt-injection]] defenses or data use. 1.0 lists only general safeguards: per-person permissions, asking before sensitive actions, checking whether information suits a public channel, "smarter approvals", and admin settings and analytics. It is also unclear whether each Bot gets its own VM.

An unofficial reconstruction of the shipped macOS app (0.18) shows an Electron main process, a coordinator/host split and a remote sandbox "box". Its README credits the app to Anysphere, which makes [[cursor|Cursor]]. This is third-party reverse engineering, not an xAI statement (`sources/grok-bot-reconstructed-readme.md`).

## Availability

The beta was for SuperGrok, Plus and Heavy subscribers and for Cursor Pro, Pro+, Ultra and Teams subscribers, with a separate usage pool; Enterprise had a waitlist. In 1.0, Team Bots are on Team and Enterprise plans and Meetings on Team, Enterprise and Ultra. The plan names changed between the two posts and are ambiguous. Cursor was renamed Grok Build on 2026-11-30.

## Open-source imitations

Grok Bot is the most-cloned of the four. The three largest clones target it:

- [[openmausbot-codebase-study-2026|OpenMausBot]]: a real chief-of-staff hierarchy over the user's own CLIs.
- [[rakazo-codebase-study-2026|Rakazo]]: a Pi-library loop with an LLM approval judge and teach-by-demonstration playbooks.
- [[kwant-codebase-study-2026|kwant]]: verified tasks enforced by SQLite triggers.

[[anymodelbot-codebase-study-2026|AnyModelBot]] also lists Grok Bot as a target. [[hermes-proactive-radar-codebase-study-2026|Hermes Proactive Radar]] does not clone Grok Bot, but its pattern mining is the closest open version of learning routines by watching.

## Related

- [[claude-duet]], [[openai-dots]], [[meta-muse]]
- [[always-on-agent-implementations]]

## References

- [[introducing-grok-bot-xai-2026]]
- [[grok-bot-1-0-xai-2026]]
