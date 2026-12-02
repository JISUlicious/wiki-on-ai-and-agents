---
title: "OpenDuet codebase study (ychampion/openduet @ cbffe2a298, December 2026)"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - openduet-codebase-study-2026-12-01.md
  - openduet-readme.md
year: 2026
url: https://github.com/ychampion/openduet
status: complete
importance: medium
tags:
  - 2026
---

# OpenDuet codebase study (December 2026)

Read on 2026-12-01 from [ychampion/openduet](https://github.com/ychampion/openduet) at commit `cbffe2a298` (HEAD dated 2026-10-26, version `0.3.1`; last push 2026-10-25). Source files, `docs/` and the numbered design records in `.agents/notes/` were read, plus the README. Nothing was installed, built or run, so this page records what the code and docs say, not how well it works. Raw notes with file paths: `sources/openduet-codebase-study-2026-12-01.md`; README snapshot: `sources/openduet-readme.md`.

## Summary

OpenDuet is a self-hosted, open-source clone of [[claude-duet|Claude Duet]], an [[always-on-agent]] work partner with a model of the user's choice. It imitates Duet closely in shape: tasks, memory, connected accounts, recurring work, a sandbox computer the person can watch and take over, and morning briefs. The repo even ships its own feature-by-feature comparison against Claude Duet and lists wallets (Link/Shop Pay) and native mobile apps as the main gaps.

The architecture is a **thin harness plus a fat broker**. The inner loop is a pinned [[hermes-agent|Hermes Agent]] release (v2026.9.7) with almost everything turned off: Hermes memory, cron, skill curator, tool-search bridge and file/shell built-ins are disabled, and only `todo` and (budget permitting) `delegation` remain. A single Hermes plugin forwards every tool call to OpenDuet's **effect broker**, which owns jobs, triggers, approvals, memory, privacy routing, the sandbox, channels and learning. One fresh Hermes container serves exactly one attempt; the conversation is replayed from Postgres with a rolling summary.

The project is small by adoption (12 stars, 2 forks at read time) but very large by code (~370k non-test TypeScript lines, 895 test files, 140 migrations). The docs are evidence-oriented: most claims name a backing test and mark what is explicitly not claimed. The scale relative to adoption suggests heavy agent-assisted authorship.

## Architecture

| Area | What the code does |
|---|---|
| **Process model** | Docker Compose: Postgres 17, a migration/roles job, `openduet-cells` (sole holder of the Docker socket, which the docs call host-root equivalent), the `openduet` service (owner API plus broker/gateway), a warm runtime cell, and the web app, on four networks. Needs an always-on x86-64 Linux host with 8 GB RAM. |
| **Jobs / scheduler** | `AttemptRunner` claims one bounded attempt per job under a lease and epoch. pg-boss 12 queues split work into `interactive`, `background` and `quiet` lanes, and a `FairScheduler` round-robins slots so background work never starves the person's messages. Long work runs in "shifts", with plain code (no model) deciding finish, checkpoint, or stop-and-ask between them. |
| **Triggers** | Three kinds: `schedule` (cron or RFC 5545 rrule plus timezone), `event` (a connector event such as new mail, polled every 300 s by default) and `watch` (an event plus a **predicate evaluated before waking any model**). The model can also call `job.wait` to park on a timer or event. |
| **Pulse** | A 60-second assistant tick that **never calls a model**. It reads saved state and surfaces at most three suggestions: an upcoming watched meeting, an unresolved needs-you item, or a stalled task. |
| **Model loop** | Pinned Hermes over HTTP (`/v1/runs`, SSE events, approval/stop/steer). OpenDuet applies 12 reviewed patch seams to Hermes, checked against original source hashes, so it is no longer strictly unmodified. A runaway detector stops repeated paragraphs. |
| **Model gateway** | Fireworks, Anthropic, OpenAI, Google, OpenAI-compatible and a ChatGPT-subscription OAuth route. Budget is reserved before credentials are injected. A **privacy router** keeps sensitive conversations (health, therapy, finances) on a local model only, and redacts everything else through a per-conversation vault before cloud calls. |
| **Sandbox** | Runtime cell: non-root, read-only root, dropped capabilities, internal-only network that reaches only the broker. Sandbox computer: one Xvfb/openbox/Chromium desktop per job, with watch, take-over and hand-back (take-over bumps a control epoch so all planned agent actions are refused). Adapters for Docker, E2B, Daytona, Modal and Maritime with fixture tests. |
| **Browser** | Optional separate Playwright worker that owns Chromium on its own networks; the agent sees only semantic broker tools, never a Playwright handle. A paired desktop companion plus browser extension covers the user's own machine. |
| **Action gate** | Every side effect is a typed, recorded, idempotent broker action. Effect classes `read`, `write_reversible`, `write_external`, `spend`. Approvals bind the exact **payload hash**, so one changed byte needs a new approval. |
| **Credentials** | The Hermes plugin holds no credentials; the gateway injects them after budget reservation. The DB service role cannot read the `secret` table. Money actions require step-up re-authentication with a 2-minute token bound to the approval and payload hash. |
| **Memory** | Postgres is the authority: evidence plus versioned claims, `tsvector` search, optional embeddings. Markdown in git is only a view. Capture reads only the person's own messages; "off the record" skips capture. |
| **Notifications** | Push policy with quiet hours, batching and a daily cap; `soon` (6/day) and `urgent` (3/day) lanes. An escalation ladder (push, then SMS after 3 min, then a phone call) applies only to deadlines the person set, and the texts carry no title so lock screens leak nothing. |
| **Channels** | Web app/PWA, Web Push, Twilio SMS, ElevenLabs voice calls, the device companion, and an inbound MCP server. No Slack, Telegram or WhatsApp chat channel. |

## Key design choices

- **Origin trust on payload fields.** For `write_external` and `spend`, the recipient, destination, amount and resource must trace to the owner or a verified connector. An address read off a web page is refused as an untrusted origin. This is a concrete structural defence against [[prompt-injection]] and [[indirect-prompt-injection]].
- **Deterministic gates over model judgment.** Don't-rule matching ("never book Ryanair"), money detection, auto-review tiering, proactive-send confidence scoring, situation urgency, push/reach policy and the waiting-on detector are all pure functions. The `person` tier (spend, external send, delete, credentials, unconfirmed recipient) always asks and never consults the model reviewer.
- **Graduated autonomy.** Per task kind the person picks `draft`, `when_confident` or `always`. Proactive sends use an arithmetic confidence score (standing instruction +0.6, stated preference +0.3, similar past action +0.15, refusal/undo −0.5, untrusted recipient → 0) against a 0.6 threshold. "Send it" counts only from the person's own words in the current turn, never from quoted or tool text.
- **No replay of unknown outcomes.** Approved actions resume from stored bytes by id; a lost acknowledgement is recorded as unknown and never re-run.
- **Narrow, gated learning.** Owner corrections become episodes; candidate procedures go through baseline-vs-candidate evaluation, canary and promotion in a separate process. Only one task family is wired up. Engine-written skills are taint-checked and held for hash approval if they saw anything but the owner's own words.

## Gaps vs Claude Duet

- No VM isolation: containers on a shared kernel, and the docs say so.
- No wallet or payment integration, no native mobile apps (acknowledged by the repo).
- No messenger channels (Slack/Telegram/WhatsApp).
- No routines learned by watching the screen; learning is correction-driven.
- No supervisor or bot-to-bot orchestration; multiple persona agents share one broker with @-mention routing, plus in-turn Hermes helpers (up to 3, one level deep) and an off-by-default multi-person "rooms" preview.
- Cloud sandbox adapters were not verified live; `apps/web`, `egress/`, `evals/` and most of `memory/` were not read.

## Maturity

12 stars / 2 forks at read time; version 0.3.1; last push about five weeks before the read. 895 test files and a conformance suite (scenarios on disposable Postgres plus live Compose), and the docs record live runs on hosted models. None of these tests were executed for this study.

## Notable quote

> "A monitor that wakes a model to look at an unchanged feed is not watching, it is spending" — code comment on watch triggers

## Concepts & entities

[[claude-duet]] · [[always-on-agent]] · [[hermes-agent]] · [[nous-research]] · [[openclaw]] · [[openai-dots]] · [[grok-bot]] · [[meta-muse]] · [[prompt-injection]] · [[indirect-prompt-injection]] · [[computer-use-agent]] · [[mcp]] · [[guardrailing]] · [[semantic-memory]] · [[procedural-memory]] · [[agent-skills]] · [[context-compaction]] · [[hermes-agent-codebase-study-2026]] · [[rakazo-codebase-study-2026]] · [[openmausbot-codebase-study-2026]] · [[kwant-codebase-study-2026]]

## References

- Repository: https://github.com/ychampion/openduet @ `cbffe2a298` (read 2026-12-01; nothing executed)
- Raw notes: `sources/openduet-codebase-study-2026-12-01.md`
- README snapshot: `sources/openduet-readme.md`
