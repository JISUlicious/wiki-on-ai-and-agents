---
title: "How we build safety, security, and privacy into dots"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - dots-safety-openai-2026.md
authors:
  - "[[openai]]"
year: 2026
venue: OpenAI blog (Safety, Security)
url: https://openai.com/index/how-we-build-safety-security-and-privacy-into-dots/
tags:
  - 2026
  - blog
status: complete
importance: medium
---

# How we build safety, security, and privacy into dots

**Source**: `sources/dots-safety-openai-2026.md` (fetched 2026-12-01 from [openai.com/index/how-we-build-safety-security-and-privacy-into-dots](https://openai.com/index/how-we-build-safety-security-and-privacy-into-dots/))
**Author**: [[openai|OpenAI]]
**Date**: **2026-09-29**, the same day as [[introducing-dots-openai-2026|the launch post]]. It carries the same 2026-11-03 update note adding GPT-6.1 Terra.

## Summary

OpenAI describes the layers of protection around [[openai-dots|dots]], its [[always-on-agent|always-on agents]]. Each dot has its own computer and works toward goals between conversations. The layers are:

1. **The model:** [[gpt-6-astra|GPT-6 Astra]], trained to grasp intent, stay in scope, ask focused questions, and refuse bio and cyber misuse.
2. **Security for acting agents:** ChatGPT's encryption, access controls and account-compromise detection, plus defenses against [[prompt-injection]] (tool restrictions, pre-action checks, monitoring).
3. **A protected workspace**, secure sign-in, action rules, Custom Rules, and a separate **Auto-review** check.

Behavior monitoring watches dots as they plan and act. If it flags something, it pauses the work and shows the user a warning. Human and automated [[red-teaming]] test shifting instructions, ambiguous requests and attempts to exceed permissions. A system card holds the evaluation details.

## Architecture

- **Cloud workspace per dot:** a computer where it browses, analyzes, creates files and runs tools, and keeps working without the user present. OpenAI maintains the Linux OS and Chrome browser. Sandboxing limits what code and tools can reach, and users' environments are isolated from one another.
- **Control-plane separation:** dots run code apart from the systems that coordinate their work and enforce safeguards. A dot cannot change or turn off required checks, and the Auto-review controls sit outside anything a dot can modify.
- **Optional local connection:** the user may connect their own computer (local files, coding tools). That connection stays under a local sandbox and action checks. Microphone and camera need device permissions.
- **Secure sign-in:** the **model is paused** while the user fills a secure login form. Credentials go straight to the browser environment and never enter the model's context. Saved passwords flow through a **dedicated encrypted credential service**. The caveat: a secret pasted into a message or document may still be visible to the model.
- **Memory and context:** each dot builds its own context, which the user can reset. Agents it delegates to are told to keep only what the task needs. Disconnecting an app stops new sharing, but what was already learned stays in context.
- **Activity View** (desktop) shows ongoing and delegated tasks. The user can add context, correct, redirect or stop.

## Proactive research

Alongside assigned work, dots start **background research tasks**, for example noticing a change to the user's travel plans. These run in the dot's cloud environment with **read-only tools** on permitted connected sources, and they write **private notes** back to the dot. The limits are **enforced in code**: no sending messages, no editing app content, no browser or desktop control. Any follow-up action goes through the normal rules. OpenAI does not train directly on research threads or notes, but a note pulled into an eligible conversation may enter training under the user's settings. The post gives no cadence.

## Action rules

| Category | Examples | Handling |
|---|---|---|
| Free | reading permitted data, analysis, drafting in conversation | No extra review |
| Recipient-scoped authorization | sending messages, sharing files | More sensitive data needs a more specific recipient: health data needs a *named* recipient; email or phone defaults to a *class* of recipient, which a Custom Rule can widen |
| Approval | purchases with cards already saved on a merchant's site | User approves |
| Confirm every time | permanent deletion, unrecognized software, new security-sensitive access | Confirmed per action |
| Hand back to user | changing a password, moving money between financial accounts | The dot helps with the task around it but cannot do these steps |

Authorization stays tied to the task's instructions and does not widen when work continues later or is delegated. **Custom Rules** (for example, never send emails) apply to delegated and background work too. Dots can draft rules, but changing them needs the user's approval, and rules cannot remove mandatory confirmations.

**Auto-review** is a separate safety system that checks planned steps against instructions, Custom Rules and safety requirements, for example the recipient and body of an email. If it allows a step, the dot runs it. If it blocks one, it gives the dot the reason, and the dot can ask the user, try a permitted alternative, hand the step back, or stop. Ordinary read-only steps skip Auto-review.

## Entities Mentioned

- [[openai]]: vendor.
- [[openai-dots]]: subject.
- [[gpt-6-astra]]: the model layer.
- [[chatgpt]]: shared security base and app permissions (shared with ChatGPT Work and Codex).

## Concepts Discussed

- [[always-on-agent]]: dots as agents with ongoing responsibility.
- [[prompt-injection]]: the main threat from content the agent reads.
- [[computer-use-agent]]: the sandboxed cloud workspace.
- [[red-teaming]]: human and automated adversarial testing.

## Notable Quotes

> "Your approval cannot override core safety requirements." ([[openai|OpenAI]])

## Related

- [[claude-duet-safety-anthropic-2026]]: Anthropic's parallel post. Both use an action check outside the model and keep credentials out of the model's context. They differ on payments: Duet uses a one-time Link card, while dots use cards already saved at the merchant.
- [[introducing-muse-meta-2026]]: Meta's Sentinel-agent approach.

## References

_Original source: `sources/dots-safety-openai-2026.md`_
