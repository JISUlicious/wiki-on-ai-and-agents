---
title: "Introducing dots"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - introducing-dots-openai-2026.md
authors:
  - "[[openai]]"
introduces:
  - "[[openai-dots]]"
year: 2026
venue: OpenAI blog (Product, Company)
url: https://openai.com/index/introducing-dots/
tags:
  - 2026
  - blog
status: complete
importance: medium
---

# Introducing dots

**Source**: `sources/introducing-dots-openai-2026.md` (fetched 2026-12-01 from [openai.com/index/introducing-dots](https://openai.com/index/introducing-dots/))
**Author**: [[openai|OpenAI]]
**Date**: **2026-09-29**. An update note dated 2026-11-03 adds GPT-6.1 Terra to the models that power dots.

## Summary

OpenAI launches [[openai-dots|dots]], which it calls always-on agents meant to handle almost any work ([[always-on-agent]]). A dot is powered by [[gpt-6-astra|GPT-6 Astra]], has its own cloud computer and browser, learns from feedback over time, and works toward the user's goals around the clock. Through OpenAI's plugin ecosystem it reaches 4,000+ apps. Each user starts with one *primary dot* that they name. OpenAI says it envisions teams of dots working together later.

You reach the dot in [[chatgpt|ChatGPT]] (desktop, web, mobile) and in Slack and Microsoft Teams, with texting coming soon. You can message it or call it by voice, and context carries across every channel. Internal examples include triaging a Slack bug report, turning a design into a working app, and keeping a planning cycle in sync. An outside tester's dot noticed a forgotten invoice, prepared it, and sent it after he approved.

The post also previews **specialist dots** for organizations. These get their own identity, credentials, IT-provisioned hardware and deep links to systems of record, starting as enterprise pilots. OpenAI is also integrating them with [[microsoft|Microsoft]] Agent 365 governance.

## Product facts

| Item | Detail |
|---|---|
| Vendor | [[openai\|OpenAI]] |
| Model | [[gpt-6-astra\|GPT-6 Astra]]; GPT-6.1 Terra added 2026-11-03, and a dot can use different models for different parts of its work |
| Launch | 2026-09-29, rolling out |
| Availability | Pro and Business Premium in eligible markets. Enterprise (incl. Edu, Healthcare) as a beta that a workspace admin enables |
| Pricing | First dot included at no extra cost, plus an allowance for deeper work (extended limits in the first month). Talking to a dot does not count toward ChatGPT limits; tasks it starts in Codex or ChatGPT Work do. More dots and paid speed or volume scaling are planned |
| Surfaces | ChatGPT desktop, web and mobile (setup on desktop first); Slack; Teams; voice calls; texting coming soon |
| Compute | Own cloud computer and browser. The user can open the dot's computer to inspect it, and can optionally let it connect to and use their laptop |

## How "proactive" is defined

When you are not actively working with it, the dot looks for ways to help in the background. OpenAI calls this **proactive research**. It uses already-connected apps through **read-only** tools that cannot send messages, change app content, or control the browser or computer. The post gives no check-in cadence.

## Safeguards

- **Sandbox:** each dot works on its own cloud computer, and the user's machine stays separate unless they connect it.
- **Credentials:** saved passwords can be used for sign-in without exposing them to the model.
- **Monitoring:** watches for malicious instructions ([[prompt-injection]]) and harmful behavior, and can pause or stop the dot.
- **Permissions:** app access is managed through ChatGPT's existing app controls. Built-in rules decide when the dot acts alone and when it asks. **Custom Rules** let the user allow, require approval for, or block specific actions. Built-in safety requirements always apply.
- **Auto-review:** checks actions that could affect accounts or share information against instructions, Custom Rules and safety requirements, and decides whether to proceed, ask, or hand the step back. Changing a password always stays with the user.
- **Activity View** shows progress, including background work, and lets the user redirect.
- **Data use:** business, enterprise and edu content is not used for training by default. Personal plans have a toggle. OpenAI does not train directly on proactive research or a dot's notes to itself, but notes pulled into an eligible conversation may be used.

## Entities Mentioned

- [[openai]]: vendor.
- [[openai-dots]]: the product introduced.
- [[gpt-6-astra]]: the launch model.
- [[chatgpt]]: the primary surface and source of app permissions.
- [[microsoft]]: Agent 365 integration for specialist dots.

## Concepts Discussed

- [[always-on-agent]]: OpenAI's own framing.
- [[computer-use-agent]]: the dot's cloud computer and browser.
- [[prompt-injection]]: one of the threats the monitoring addresses.
- [[multi-agent]]: future "teams of dots" and dots delegating to other agents.

## Notable Quotes

> "sometimes before you even think to ask" ([[openai|OpenAI]])

## Related

- [[dots-safety-openai-2026]]: companion safety post, same date.
- Peer launches: [[introducing-claude-duet-anthropic-2026]], [[introducing-grok-bot-xai-2026]], [[introducing-muse-meta-2026]].

## References

_Original source: `sources/introducing-dots-openai-2026.md`_
