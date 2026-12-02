---
title: "Introducing Muse: The World's First Personal AI Agent Built for Everyone"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - introducing-muse-meta-2026.md
authors:
  - "[[meta]]"
introduces:
  - "[[meta-muse]]"
year: 2026
venue: Meta Newsroom (about.fb.com)
url: https://about.fb.com/news/2026/09/introducing-muse
tags:
  - 2026
  - blog
status: complete
importance: medium
---

# Introducing Muse: The World's First Personal AI Agent Built for Everyone

**Source**: `sources/introducing-muse-meta-2026.md` (fetched 2026-12-01 from [about.fb.com/news/2026/09/introducing-muse](https://about.fb.com/news/2026/09/introducing-muse))
**Author**: [[meta|Meta]] Newsroom (no individual byline)
**Date**: **2026-09-08** (page shows a later update date of 2026-11-10). A related item says Muse reached Singapore on 2026-10-27.

## Summary

[[meta|Meta]] introduces [[meta-muse|Muse]], a consumer personal AI agent that proactively helps with goals and suggests ideas ([[always-on-agent]]). It is powered by **Muse Spark**, described as Meta's most capable model to date and built for agentic work. Muse runs on **Muse Secure VM**, a dedicated cloud virtual machine that holds both the agent and the user's data. You talk to it like messaging a person, in the Muse app or directly in **WhatsApp**.

Muse handles single tasks (sending email, booking travel) and long-term goals. It turns a shared goal into a personalized plan, coordinates time and resources, and moves the work forward alone. It can open a browser, fill out forms and negotiate (selling a car, lowering a bill). It keeps working after the app closes, and comes back when something changes or when it needs approval.

## Product facts

| Item | Detail |
|---|---|
| Vendor | [[meta\|Meta]] |
| Model | Muse Spark (no wiki page yet) |
| Launch | 2026-09-08, US rollout. Singapore added 2026-10-27 |
| Surfaces | iOS, Android, muse.ai, and WhatsApp. AI glasses coming soon |
| Pricing | Free for most needs, with subscription plans for heavier use |
| Payments | Link by Stripe (a one-time-use card). Meta calls Muse the first agent covered by Link's purchase protections. Shop Pay coming soon |
| Credentials | 1Password support coming soon |

## How "proactive" is defined

Muse remembers what matters to the user and makes **unprompted suggestions**, acting on details mentioned only once. Examples: turning a saved Instagram recipe reel into a grocery list, or remembering friends' dietary restrictions before it sends invites. On long tasks it returns when something changes. No check-in cadence or scheduler is described.

## Architecture: Muse Secure VM

- **Dedicated cloud computer per user**, contained so no other agent can reach it. The agent, the user's data and the credentials for connected services all live there. Memory therefore sits inside the per-user VM, not in a shared service.
- **Sentinel agent:** a separate agent on the same machine, isolated from Muse at the system level. **No outbound traffic** from Muse reaches the internet unless Sentinel approves it, and Sentinel asks the user when needed. This is Meta's action and egress gate, implemented as a second agent rather than a classifier.
- **Credentials:** shared credentials go into secure storage that Muse can use without seeing them. Muse also cannot see passwords the user types into the browser.
- **Approvals:** Muse checks with the user before sensitive actions such as sending email or making a purchase.
- **Audit trail** of everything it has done and plans to do.
- **Scoped access:** per-app permissions, for example email read-only versus send. Access can be changed or revoked at any time.
- **Privacy:** conversations and VM data are not shared with Meta's ad systems. Users can opt out of training use, and can tell Muse to forget specific things.
- **Planned: Muse Confidential VM**, promised for later in 2026. The whole VM, data and conversations included, would be encrypted with a key only the user holds, so not even Meta could access it.

The post does not mention [[prompt-injection]] or external testing.

> [!warning] Contradiction
> Meta's headline calls Muse the world's first personal AI agent built for everyone, and it says no other agent has its VM protections. But [[grok-bot|Grok Bot]] launched on 2026-08-11 ([[introducing-grok-bot-xai-2026]]), four weeks earlier, and personal agents such as [[openclaw|OpenClaw]] came before both. The "first" claim only holds under Meta's own qualifiers: free, consumer, no learning curve. Later posts also describe comparable isolation, such as Claude Duet's credential proxy and isolated browser VM ([[claude-duet-safety-anthropic-2026]]).

## Entities Mentioned

- [[meta]]: vendor.
- [[meta-muse]]: the product introduced.

## Concepts Discussed

- [[always-on-agent]]: proactive, keeps working after the app closes.
- [[computer-use-agent]]: Muse drives a browser and fills forms inside its VM.
- [[long-term-memory]]: remembers details mentioned once, with a user-controlled forget.

## Notable Quotes

> "Nothing Muse does reaches the internet unless the Sentinel approves it" ([[meta|Meta]])

## Related

- Meta refers to two companion posts, "How We Built Safety Into Muse" and "How We Designed Muse". They are not ingested.
- Peer launches: [[introducing-claude-duet-anthropic-2026]], [[introducing-dots-openai-2026]], [[introducing-grok-bot-xai-2026]].
- [[hermes-agent]]: an earlier personal-agent project in the wiki.

## References

_Original source: `sources/introducing-muse-meta-2026.md`_
