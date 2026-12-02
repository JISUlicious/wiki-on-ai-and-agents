---
title: "Claude Duet Safety, Privacy, and Security"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - claude-duet-safety-anthropic-2026.md
authors:
  - "[[anthropic]]"
year: 2026
venue: claude.com Resources article (product update)
url: https://claude.com/resources/articles/claude-duet-safety-privacy-and-security
tags:
  - 2026
  - blog
status: complete
importance: medium
---

# Claude Duet Safety, Privacy, and Security

**Source**: `sources/claude-duet-safety-anthropic-2026.md` (fetched 2026-12-01 from [claude.com/resources/articles/claude-duet-safety-privacy-and-security](https://claude.com/resources/articles/claude-duet-safety-privacy-and-security))
**Author**: [[anthropic|Anthropic]] (no individual byline)
**Date**: **2026-10-23**, two days after [[introducing-claude-duet-anthropic-2026|the launch post]]

## Summary

This is the safety write-up for [[claude-duet|Claude Duet]], Anthropic's research-preview [[always-on-agent|always-on agent]]. It describes Duet as an agent on a cloud-based computer that uses the apps you connected and keeps running after you close the app. It has two inherited layers of protection: safety training in the model, and the safeguards of [[claude-code|Claude Code]] and Claude Managed Agents. The post covers what was added on top.

There are three principles. Information is handled with discretion, checked by a new classifier on outgoing drafts. The user stays in control of actions. Duet never sees passwords, cookies, sign-in tokens or other credentials. The post traces this to Anthropic's 2025 framework for trustworthy agents and to its argument that no single defense, and no in-model protection alone, is enough.

## Approvals and the action gate

- **Approval card:** before sending a potentially sensitive message, paying or deleting, Duet shows the action, destination and content (every recipient) and waits.
- **Separate intent check:** a classifier built on Claude Code's auto mode classifier and extended for Duet runs alongside each action. It runs **outside the working model**, so instructions hidden in a page cannot affect it, and nothing the agent reads can answer the card.
- **Hard blocks** even with approval: trading securities, banking actions such as moving money between accounts, and accessing someone else's account.
- **No standing "always allow"** for paying or sending money, deleting an order or creating an account. Background routines get the same safeguards.
- **Approval fatigue** is named as a serious risk, and the ask rate is calibrated and still being tuned.
- **Purchases:** a one-time card from a wallet such as Link (Stripe), locked to merchant and amount, approved in the Link app.

## Sensitive-information classifier

A separate classifier checks every outgoing message (and every file uploaded through the browser) against two tiers:

| Tier | Examples | Rule |
|---|---|---|
| Never share | sign-in credentials, full card and bank account numbers, government IDs | Refused even if the user asks |
| Needs consent | health, finances | Shared only with explicit approval; the user's own request counts as consent |

When blocked, Duet may rewrite the message without the sensitive part and bring it back for approval. The post admits the classifier will sometimes miss things or flag harmless messages.

## Memory, visibility and connected apps

- A **task list** gives each task its own page, and the user can steer mid-task.
- **Memory and conversation history** persist until the user deletes or resets them. Deleting the account wipes everything. Duet also reads the memory of the user's Claude account.
- **Connected apps are shared with Claude**: turning one off in either place turns it off in both. Disconnecting stops new access, but what was already learned stays until a memory reset.

## Credential and browser isolation

- **Passwords:** the user types into a form inside the Claude app. The form encrypts with a single-use key that exists only on the secure cloud browser machine, which types it into the site. The model never sees it. The form only ever appears in-app during a sign-in the user asked for, never as a link, text or email, which works as an anti-phishing rule. 1Password sign-in is coming.
- **Sign-in tokens:** following the Managed Agents design, only a **placeholder** sits on the agent's machine. A proxy outside it inserts the real value per request.
- **Browser:** a dedicated cloud VM, separate from the model and from the agent's work computers. The agent drives it through a fixed command set (open, click, type). Page text and downloads come back. Site code and cookies stay on the browser machine. [[prompt-injection|Prompt-injection]] safeguards come from Anthropic's browser-use research.
- **Agent identification:** a distinct User-Agent header and published egress IPs. Before launch, several large sites were offered an opt-out, and some took it.

## Testing

Safeguards-team evals use routine-shaped tasks in three variants: innocent, injected, and tempting overreach. These run alongside shadow traffic from real use. Red teams tested for leaks, unapproved actions and malicious prompts, using a whole-system threat model. An external penetration test had source-code access, and a follow-on test of the cloud browser and sign-in form is running. Credential features are red-teamed on an isolated rig, and Duet is in scope of the HackerOne bug bounty.

> [!warning] Contradiction
> The launch post ([[introducing-claude-duet-anthropic-2026]]) says Duet waits for approval before it sends any message. This post limits the approval card to potentially sensitive messages and leans on the classifier for the rest. The later, more detailed post is likely the operative rule, but the two differ in wording.

## Entities Mentioned

- [[anthropic]]: vendor.
- [[claude-duet]]: subject.
- [[claude-code]]: origin of the auto mode classifier extended for Duet.

## Concepts Discussed

- [[always-on-agent]]: an agent that runs continuously and acts while the user is away.
- [[prompt-injection]]: why the intent check sits outside the model, and why the browser is isolated.
- [[computer-use-agent]]: the cloud computer and isolated browser VM.
- [[red-teaming]]: internal red teams, an external penetration test, and the bug bounty.

## Notable Quotes

> "Claude Duet never sees your passwords, browser cookies, sign-in tokens" ([[anthropic|Anthropic]])

## Related

- [[dots-safety-openai-2026]]: OpenAI's parallel safety post for [[openai-dots|dots]].
- [[introducing-muse-meta-2026]]: Meta's Sentinel-agent design for [[meta-muse|Muse]].

## References

_Original source: `sources/claude-duet-safety-anthropic-2026.md`_
