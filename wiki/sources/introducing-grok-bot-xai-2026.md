---
title: "Introducing Grok Bot"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - introducing-grok-bot-xai-2026.md
authors:
  - "[[xai]]"
introduces:
  - "[[grok-bot]]"
year: 2026
venue: grok.com News
url: https://grok.com/news/introducing-grok-bot
tags:
  - 2026
  - blog
status: complete
importance: medium
---

# Introducing Grok Bot

**Source**: `sources/introducing-grok-bot-xai-2026.md` (fetched 2026-12-01 from [grok.com/news/introducing-grok-bot](https://grok.com/news/introducing-grok-bot))
**Author**: no byline. The page footer reads "SpaceX Super Intelligence LLC", and the post calls the internal team "SpaceXSI". The wiki files the Grok vendor under [[xai]].
**Date**: **2026-08-11** (beta launch)

## Summary

The Grok team launches [[grok-bot|Grok Bot]] in beta, pitched as a team of always-on agents ([[always-on-agent]]). Bots have their own cloud computer, sign into the tools you already use, and work across apps, inboxes and websites, including ones with no clean API or [[mcp|MCP]]. They finish jobs end to end and come back only when they need approval. The product began as an internal prototype that spread across the company: sales outbound, marketing, office operations, bug fixes.

The main difference from Duet and dots is that Grok Bot is a **team of Bots**, not a single agent. Users often run several Bots in parallel with a chief-of-staff Bot managing specialists. Bots message each other, share context in threads, and coordinate in group chats, pulling the human in only for judgment calls ([[multi-agent]]).

## Product facts

| Item | Detail |
|---|---|
| Vendor | Grok / SpaceXSI (filed as [[xai]]) |
| Model | Not named in the post |
| Launch | 2026-08-11, beta |
| Availability | SuperGrok, SuperGrok Plus and SuperGrok Heavy; [[cursor\|Cursor]] Pro, Pro+ and Ultra; Cursor Teams Standard and Premium. Enterprise waitlist |
| Pricing | Its own usage pool, separate from Grok and Cursor plan usage |
| Surfaces | macOS desktop app and iOS; one thread continues across both |
| Compute | A cloud computer that Bots share (wording ambiguous) and use to sign into apps and websites |

## How "proactive" is defined

The beta treats proactivity as something learned over time. After a few tasks a Bot picks up your voice and edge cases and learns when to ping versus keep going. It follows up on dropped threads, nudges stalled handoffs, and over time picks up work before you ask. The post gives no scheduler or check-in cadence.

## Other mechanics

- **No workflow setup:** you just message a Bot. The post sets this against tools that make you build routines first.
- **Show-me learning:** a Bot can follow along while you do a job, save it as a **routine**, take corrections, and run it alone next time ([[procedural-memory]]).
- **Memory:** Bots remember conversations and preferences. Where that memory is stored is not stated.
- **Approvals:** Bots come back when something needs approval. No action classifier, credential-isolation design or [[prompt-injection]] defense is described.

> [!note] Unknowns
> The post says nothing about safety architecture: no credential handling, sandbox isolation, action gate or data-use policy. The phrase that Bots share a computer of their own leaves unclear whether each Bot has its own VM or a user's Bots share one.

## Entities Mentioned

- [[xai]]: the Grok vendor (branded SpaceXSI on this page).
- [[grok-bot]]: the product introduced.
- [[cursor]]: Cursor subscribers get access. The site's news list also shows "Cursor is now Grok Build" (2026-11-30).

## Concepts Discussed

- [[always-on-agent]]: the vendor's own framing.
- [[computer-use-agent]]: Bots operate a cloud computer and the GUIs of apps that lack APIs.
- [[multi-agent]]: chief-of-staff plus specialist Bots, and group chats.
- [[procedural-memory]]: workflows saved as routines from demonstration.

## Notable Quotes

> "only come back when something needs your approval" (Grok Bot launch post)

## Related

- [[grok-bot-1-0-xai-2026]]: the 1.0 update (2026-11-11).
- Peer launches: [[introducing-claude-duet-anthropic-2026]], [[introducing-dots-openai-2026]], [[introducing-muse-meta-2026]].
- Open-source predecessors in the wiki: [[openclaw]], [[hermes-agent]].

## References

_Original source: `sources/introducing-grok-bot-xai-2026.md`_
