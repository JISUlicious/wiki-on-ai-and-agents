---
title: Meta Muse
type: entity
created: 2026-12-02
updated: 2026-12-02
sources:
  - introducing-muse-meta-2026.md
status: complete
importance: medium
tags:
  - product
developer: [[meta]]
release_date: 2026-09-08
---

# Meta Muse

[[meta|Meta]]'s personal AI agent, launched in the US on 2026-09-08 and in Singapore on 2026-10-27. It runs on Meta's Muse Spark model and is available on iOS, Android, muse.ai and WhatsApp, with AI glasses announced. It is free for most use, with paid plans. See [[always-on-agent]].

## What "proactive" means for Muse

Muse offers suggestions unprompted, based on things it remembers, and comes back when something changes or it needs approval. No cadence is published.

## Architecture (as published)

- **Muse Secure VM**: one cloud VM per user. It holds the agent, the user's data and memory, and the credentials for connected services.
- **Sentinel**: a second agent on the same VM, isolated from Muse at the system level. It approves **all outbound internet traffic** and asks the user when needed. The other vendors put the action check on the action; Muse puts it on network egress.
- **Credentials** sit in secure storage Muse cannot read. Muse also cannot see passwords the user types.
- **Scoped access** per connected app (for example, read email but not send it), plus an audit trail.
- **Payments** use a Link one-time card. Meta says Muse is the first agent covered by Link's purchase protections. Shop Pay and 1Password support were announced.
- **Privacy**: no sharing with ad systems, a training opt-out, and a "forget" command.
- **Planned**: a Muse Confidential VM, encrypted with a key only the user holds.

The post says nothing about [[prompt-injection]] or external security testing.

> [!warning] Contradiction
> Meta calls Muse the "world's first personal AI agent". [[grok-bot|Grok Bot]]'s beta shipped about four weeks earlier (2026-08-11), and [[openclaw|OpenClaw]] was public by January 2026 ([[introducing-muse-meta-2026]]).

## Open-source imitations

No open-source project in this wiki targets Muse specifically. Meta's Sentinel egress gate has no direct counterpart in the clones. The closest are [[openmausbot-codebase-study-2026|OpenMausBot]]'s loopback-only bot box and [[anymodelbot-codebase-study-2026|AnyModelBot]]'s bubblewrap wrapper ([[always-on-agent-implementations]]).

## Related

- [[claude-duet]], [[openai-dots]], [[grok-bot]]

## References

- [[introducing-muse-meta-2026]]
