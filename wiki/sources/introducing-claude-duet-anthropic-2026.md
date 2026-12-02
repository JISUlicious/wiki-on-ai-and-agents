---
title: "Introducing Claude Duet"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - claude-duet-anthropic-2026.md
authors:
  - "[[anthropic]]"
introduces:
  - "[[claude-duet]]"
year: 2026
venue: claude.com blog (product update)
url: https://claude.com/blog/claude-duet
tags:
  - 2026
  - blog
status: complete
importance: medium
---

# Introducing Claude Duet

**Source**: `sources/claude-duet-anthropic-2026.md` (fetched 2026-12-01 from [claude.com/blog/claude-duet](https://claude.com/blog/claude-duet))
**Author**: [[anthropic|Anthropic]] (no individual byline)
**Date**: **2026-10-21**. A banner added 2026-10-23 points to the companion post [[claude-duet-safety-anthropic-2026|Claude Duet Safety, Privacy, and Security]].

## Summary

Anthropic opens a waitlisted research preview of [[claude-duet|Claude Duet]], a separate app in which Claude runs as a proactive, [[always-on-agent|always-on agent]]. It surfaces what needs your attention, does tasks you hand it, keeps working while you are away, and asks before it acts for you. The target users are professionals and small business owners.

Duet is built around [[claude-opus-5-5|Claude Opus 5.5]]. Anthropic presents its value as *judgment*: deciding what needs you, what can wait, and when to check first. It sends a morning brief across connected apps, watches those apps through the day, and messages you only when something needs you. It also takes on bigger jobs: dashboards, financial or sales forecasts, prototypes and web apps.

The post describes the agent as working on a virtual machine with its own browser, so neither your laptop nor your phone has to stay on. It also lists safety measures borrowed from Anthropic's other agent products. Those measures get a full treatment two days later in the safety post.

## Product facts

| Item | Detail |
|---|---|
| Vendor | [[anthropic\|Anthropic]] |
| Model | [[claude-opus-5-5\|Claude Opus 5.5]] |
| Launch | 2026-10-21, research preview by waitlist |
| Availability | US Pro, Max and Ultra subscribers first |
| Pricing | Included in the plan; shares the plan's usage limits with the rest of Claude |
| Surfaces | Standalone iOS and Android app, plus claude.ai; text or voice in one ongoing thread |
| Context | Carries over memory, skills ([[agent-skills]]) and connected apps from the user's Claude account |
| Connectors | 6,000+ connectors and plugins from the Claude Marketplace (Gmail, Slack, QuickBooks, Stripe, Gusto, LinkedIn, Docusign, HubSpot, Canva, Shopify) |

## How "proactive" is defined

- **Morning brief** of the most important items across connected apps.
- **Background check-ins every few hours.** Anthropic says it does not check nonstop because that would use up plan limits much faster. Users can set what they want to hear about and how often, and the notification judgment is still being tuned.
- **Notifications** when a background task finishes or needs review.
- Tester examples: it flagged a calendar showing booked on the wrong day, and it offered to move a call that sat right before a flight.

## Architecture and controls

- **Cloud VM with its own browser** ([[computer-use-agent]]), so tasks continue with the user's devices off. The preview cannot yet show the user that browser.
- **Credentials** are handled with the Claude Managed Agents design: Duet never directly sees passwords or sign-in tokens.
- **Action gate:** actions are approved by the auto mode classifier from [[claude-code|Claude Code]].
- **Approval flow:** before it sends a message, pays, signs a document or deletes anything, Duet shows exactly what it will do and waits for approval. Trading securities and moving money between accounts are blocked even with approval. Any app can be disconnected.
- **Sensitive-information classifier** plus a safety system prompt check each message. The strictest tier (credit card numbers, government IDs) is always refused. Health or personal-finance details go out only on explicit instruction.
- **[[prompt-injection|Prompt-injection]] defenses** come from Anthropic's browser-use research.
- **Payments** go through Link (Stripe's wallet): Duet confirms the item, Link asks the user to approve the spend, and a virtual card pays, so the real card number is not shared. Shop Pay is supported. Sign-in through 1Password is coming soon.
- **Testing:** red teams plus an external penetration-testing firm; covered by Anthropic's public bug bounty.

## Stated limitations

It may misread a thread or misjudge urgency. It is weaker at personal errands such as booking tickets. It cannot show its browser yet, and it lives in its own app apart from the main Claude app. Background checks count toward usage limits, and large tasks (a financial model, a deck) need more model turns.

## Entities Mentioned

- [[anthropic]]: vendor.
- [[claude-duet]]: the product introduced.
- [[claude-opus-5-5]]: the model Duet is built around.
- [[claude-code]]: source of the auto mode classifier; its lead appears as an internal tester.

## Concepts Discussed

- [[always-on-agent]]: Duet's framing as an agent that keeps working and comes to you first.
- [[computer-use-agent]]: the cloud VM and browser it operates.
- [[prompt-injection]]: defended against with browser-use research.

## Notable Quotes

> "checks with you before it acts on your behalf" ([[anthropic|Anthropic]])

## Related

- [[claude-duet-safety-anthropic-2026]]: companion safety post (2026-10-23).
- Peer launches: [[introducing-dots-openai-2026]], [[introducing-grok-bot-xai-2026]], [[introducing-muse-meta-2026]].
- Earlier personal-agent projects in the wiki: [[openclaw]], [[hermes-agent]].

## References

_Original source: `sources/claude-duet-anthropic-2026.md`_
