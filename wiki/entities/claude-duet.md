---
title: Claude Duet
type: entity
created: 2026-12-02
updated: 2026-12-02
sources:
  - claude-duet-anthropic-2026.md
  - claude-duet-safety-anthropic-2026.md
status: complete
importance: high
tags:
  - product
developer: [[anthropic]]
model: [[claude-opus-5-5]]
release_date: 2026-10-21
---

# Claude Duet

[[anthropic|Anthropic]]'s always-on personal agent, launched as a waitlisted research preview on 2026-10-21. It is a separate app (iOS, Android, claude.ai), not a mode of the main Claude app. Duet keeps one ongoing text-or-voice thread with the user, works on cloud computers, and checks connected accounts in the background. It runs on [[claude-opus-5-5|Claude Opus 5.5]] and inherits the user's Claude memory, [[agent-skills|skills]] and connected apps (6,000+ Marketplace connectors). See [[always-on-agent]] for how it compares with the other vendors' agents.

## What "proactive" means for Duet

- A morning brief.
- Background checks of connected accounts **every few hours**, not continuously, to save plan limits. The user picks topics and frequency.
- Notifications when a task finishes or needs review.

Duet is the only one of the four vendor agents that states a check-in cadence ([[always-on-agent-implementations]]).

## Architecture (as published)

- **Cloud computers** run the agent. The **browser runs on its own dedicated VM**, separate from the model, and is driven through a fixed command set (open, click, type). Page text comes back to the model; cookies and site code stay on the browser machine.
- **Credentials**: passwords are typed into an in-app form and encrypted with a single-use key only the browser machine holds. Sign-in tokens follow the Claude Managed Agents design: the agent machine sees a placeholder, and a proxy outside it inserts the real value on each request.
- **Action gate**: the auto mode classifier from [[claude-code|Claude Code]], extended for Duet. It runs outside the working model.
- **Sensitive-information classifier** with two tiers: "never share" (credentials, card and bank numbers, government IDs) and "needs consent" (health, finances).
- **Approval cards** for send, pay, sign and delete. Securities trading, moving money between accounts and accessing someone else's account are blocked even with approval. There is no standing "always allow" for payments, order deletion or account creation.
- **Payments** use a Link one-time card or Shop Pay; 1Password support was announced as coming.
- **Identity on the web**: a distinct User-Agent and published IP ranges. Some large sites opted out before launch.
- **Memory** persists until the user resets or deletes it.

> [!warning] Contradiction
> The launch post says Duet asks before sending any message ([[introducing-claude-duet-anthropic-2026]]). The safety post limits this to "potentially sensitive" messages ([[claude-duet-safety-anthropic-2026]]).

## Safety testing

Red-teaming, an external penetration test with source-code access, and a HackerOne bug bounty ([[claude-duet-safety-anthropic-2026]]). [[prompt-injection|Prompt injection]] is addressed mainly by keeping the browser and credentials off the model's machine and by the outside classifier.

## Availability

US Pro, Max and Ultra plans first. Duet uses plan usage limits, and background checks count toward them.

## Open-source imitations

- [[openduet-codebase-study-2026|OpenDuet]] is the closest code-level clone: effect classes, payload-hash-bound approvals, a 60-second pulse that never calls a model, and push caps.
- [[suparagent-codebase-study-2026|Suparagent]] (formerly "open-duet") drives the user's own Claude Code or Codex CLI behind a three-layer approval check.
- [[anymodelbot-codebase-study-2026|AnyModelBot]] and [[kwant-codebase-study-2026|kwant]] also position themselves against Duet.

## Related

- [[openai-dots]], [[grok-bot]], [[meta-muse]]: the competing vendor agents.
- [[computer-use-agent]]: Duet's browser control is a computer-use design with the browser split off.
- [[openclaw]], [[hermes-agent]]: the open-source always-on assistants that preceded the vendor launches.

## References

- [[introducing-claude-duet-anthropic-2026]]
- [[claude-duet-safety-anthropic-2026]]
- [[always-on-agent-implementations]]
