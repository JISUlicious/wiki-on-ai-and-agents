---
title: "Hermes Proactive Radar codebase study (Naroh091/hermes-proactive-radar @ 944f34f54f, December 2026)"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - hermes-proactive-radar-codebase-study-2026-12-01.md
  - hermes-proactive-radar-readme.md
year: 2026
url: https://github.com/Naroh091/hermes-proactive-radar
status: complete
importance: medium
tags:
  - 2026
---

# Hermes Proactive Radar codebase study (December 2026)

Read on 2026-12-01 from [Naroh091/hermes-proactive-radar](https://github.com/Naroh091/hermes-proactive-radar) at commit `944f34f54f` (last push 2026-11-17, `plugin.yaml` version 0.3.1; the dashboard manifest says 0.4.1). The host's `cron/` module and `tools/cronjob_tools.py` were also read in [[hermes-agent|Hermes Agent]] at `02e447952c`. Nothing was installed, built or run, so this page records what the code says, not how well it works. `radar/store.py`, `radar/pipeline/act.py` and the simulator were not read in depth. Raw notes with file paths: `sources/hermes-proactive-radar-codebase-study-2026-12-01.md`; README as ingested: `sources/hermes-proactive-radar-readme.md`.

## Summary

Hermes Radar is a **plugin, not a standalone agent**. It makes a Hermes Agent install proactive: it watches mail, calendar, GitHub and the owner's own chats with the agent, turns them into long-lived **tasks** (a trip, an invoice, a bug report), and writes to the owner first over the Hermes gateway. It is small (27 stars, 7 forks, MIT, Python, about 29k lines) and has 61 unit-test files plus 22 end-to-end YAML scenarios.

Which product it imitates: it does **not** name or clone a vendor product. It is the closest open implementation, among those studied, of the proactive half of an [[always-on-agent]]: reading signals, deciding when to speak, and mining routines from behaviour. Its pattern mining is the nearest analogue to [[grok-bot|Grok Bot]]'s routines learned by watching. It has none of the own-computer, multi-bot or chief-of-staff features of Grok Bot, [[openai-dots|OpenAI Dots]] or [[claude-duet|Claude Duet]].

## Architecture

| Aspect | What the code does |
|---|---|
| **Process model** | Runs inside the Hermes gateway process. A dashboard FastAPI router shares the same SQLite file, using leases and fencing tokens. The scheduler runs only where the gateway's event loop runs; in CLI/TUI it does nothing. |
| **Model loop** | **No agent loop of its own.** Three kinds of model use: (1) structured one-shot calls through nine plugin-owned auxiliary model slots (`extract`, `plan`, `intent`, `preference`, `pattern`, `card`, `remind`, `consolidate`, `connector`), so the operator can pin a cheap model per step, with daily per-slot budgets; (2) **delegated jobs** run as child `hermes chat --oneshot` sessions with a turn and wall-clock budget (20 turns / 300 s, up to 60 / 900); (3) **native operations** that need no model (`gmail.reply`, `calendar.respond`, `github.comment`, `github.open_pr`, `cron.create`, `task.update`). |
| **Pipeline** | Each signal bundle goes through triage (rules, no model), extract, correlate (FTS5 candidate tasks), plan and act. A plan that claims a contradiction must cite both conflicting items or it is re-planned once. |
| **Scheduler / triggers** | Its own 60 s ticker, started from `on_session_start` and **re-armed from `post_llm_call` and `pre_gateway_dispatch`**, so it recovers after a gateway restart with no chat. Each tick delivers the outbox first, then handles due follow-ups (per-task check-back timers), syncs sources, runs jobs, expires proposals, and does quiet-hours work. Sources: polling Gmail, Calendar, GitHub and the host session DB (read-only), plus a Gmail push receiver and webhook routes that the plugin claims so no agent turn runs. |
| **Sandbox** | **None of its own.** Jobs run inside the gateway, isolated only by a working directory (a `gh repo clone` checkout for work items). |
| **Browser control** | Jobs may use the host's `browser_*` tools. The firewall docstring admits the browser is not judged at all; only the prompt and consent govern it. |
| **Channels** | The host gateway's adapters (Telegram, Discord, Slack, WhatsApp, Signal, Matrix…). Native buttons exist only on Telegram; elsewhere the owner answers in words. `/radar verify` binds the destination to the issuing chat and user, and other people's button presses are ignored. |
| **Memory / state** | One SQLite file with 16 migrations, every row scoped by profile and owner. Recall uses the host memory provider and the host `session_search` tool, filtering out cron, job and compaction turns so they do not count as the owner's own words. |
| **Credentials** | Host-resolved, per-profile secret scopes. Radar retired its own Gmail watch routine because keeping one alive would need credentials that are not Radar's to hold. |

## Action gate and approvals

Three layers of locks in code sit behind the prompts.

1. **Action classes by reversibility.** `read`, `local` (create a branch, open a PR, create a cron job, write a report) and `external` (send, reply, archive, merge, deploy, pay, book, web actions). **Unknown operations count as external**, and `gmail.create_draft` counts as external because it is one call from being sent.
2. **Trust levels.** `cautious` auto-runs reads; `balanced` adds local steps; `autonomous` adds only the external operations the owner lists. Fixed overrides on top:
   - `NEVER_AUTO`: charging payments, reserving bookings, deploying and merging never run unattended.
   - `ASK_FIRST`: `cron.create` and `task.update` always ask.
   - **Email sending always asks**, whatever the level.
   - An approval recorded by the chat model never counts for owner-only steps. The code comment cites a planted line in an email that said to accept the pending proposal.
3. **Consent and firewall at execution time.**
   - **HMAC consent tokens.** A consent binds proposal ID, plan hash, actor, destination, expiry and nonce. It lasts 30 minutes and is used once. Before acting, the job recomputes the hash of the exact parameters and refuses on mismatch. A provider error after dispatch returns "unknown" and is never retried blindly.
   - **Email is never sent by an LLM agent.** Only the deterministic native handler sends mail, and it re-reads the thread before sending.
   - **Deny-by-default firewall** on the host's `pre_tool_call` hook inside jobs. Tools are judged by name stem; shell arguments are regex-checked for merges, force-pushes, mail CLIs, `curl -X POST` and publishing; secret paths and protected branches are blocked; and hand-writes to Radar's own DB are blocked in every session.
   - **Job identity comes from an in-band prompt mark.** The first line of every job prompt is a `[radar job …]` mark. An earlier approach based on environment variables silently failed for about a week because jobs run in the gateway, not a child process. During that time the firewall did nothing and job transcripts were read as the owner's words.

On [[prompt-injection]]: outside content that gives the assistant orders is flagged as a security event, and nothing it asks for is proposed. This is a code-level example of [[indirect-prompt-injection]] handling.

## Proactivity and notification policy

- **The whole session is judged, not single turns.** While a chat is active (30 min quiet window), its signals are deferred, then judged together as resolved, open or deferred.
- **Attention decision:** `notify_now`, `digest` or `silent`. Protected categories (security, service interruption, deadline, financial loss) override any silence preference, and incomplete information turns `silent` into `digest`.
- **Pacing instead of fixed digest hours.** Up to 20 reminders a day are spread evenly over waking hours, each carrying **one** decision. Anything with a deadline within 3 h goes early. Things that cannot wait are sent as interrupts. The owner called the earlier inventory-style digest "completely unworkable".
- An unanswered decision expires after 48 h and the task is parked for a week, instead of being repeated.
- **Shadow mode by default.** The outbox sends nothing unless mode is `active`. Quiet hours hold non-urgent messages.
- **Warmup.** A model-free read of 12 months of mail and calendar builds `habits` (correspondents, recurring mail, accepted event types). It is used to tell long-time contacts from cold pitches.

## Learning and routines

- **Facts vs. hypotheses.** What the owner said or what was verified is kept apart from what a model read in a message.
- **Preferences** come from replies and engagement, and learning is asymmetric. One engagement with an item the model rated low promotes the sender. Silencing a sender entirely needs several mutes and the owner's confirmation.
- **Pattern mining** runs daily. It finds periodic patterns (at least 3 occurrences over 3 weeks) and sequence patterns over 10 weeks of signals. The model names each pattern and decides whether it is worth automating, with the job limited to preparing and reporting.
- **Ask-first cron proposals.** A mined pattern becomes an "Automate" proposal (`cron.create`, always ask-first). On approval Radar calls the host's `cronjob_manage` tool with a delivery target, verifies the job by reading it back, and later ingests the host cron output files as new signals (skipping `[SILENT]` runs). Delivery is doubled by design: host cron sends its own report, and Radar also files it as evidence.
- A quiet-hours "dreaming" pass merges duplicate tasks after model confirmation ([[memory-consolidation]]).

## Gaps and risks

- No per-bot computer, VM or sandbox. The firewall works by name and regex, and its own docstring calls it a net rather than a wall. Scripts a job writes, `ssh`, and browser actions are not judged.
- **Approved cron jobs run outside Radar's firewall.** The model-written prompt is passed to host cron without a job mark or a toolset restriction. The only guards are the read-only instruction and the owner's approval.
- The job mark carries no nonce. Forging one only *restricts* tools, so the risk looks low, but this was not verified.
- No multi-agent roles, single owner per profile. Native buttons only on Telegram.
- It reaches into host internals (memory-provider loader, direct `state.db` reads) outside the public plugin API, so a host upgrade could break it.

## Key design choices

- **The model proposes; code decides.** Attention, consent and sending are all deterministic. Many docstrings record the dated incident that led to each lock, so the code reads like an incident log.
- **Reversibility, not tool identity, decides autonomy.**
- **Everything comes from the host**: model slots, memory, session search, cron and gateway adapters. Radar adds a task model and a policy layer.
- **Can be evaluated before it speaks**: shadow mode plus a scenario simulator that replays timed mail and calendar events through the real pipeline.

## Concepts & entities

[[always-on-agent]] · [[hermes-agent]] · [[nous-research]] · [[grok-bot]] · [[openai-dots]] · [[claude-duet]] · [[openclaw]] · [[prompt-injection]] · [[indirect-prompt-injection]] · [[computer-use-agent]] · [[memory-consolidation]] · [[long-term-memory]] · [[hooks-in-modern-agents]] · [[hermes-agent-codebase-study-2026]] · [[copilotkit-opendots-codebase-study-2026]] · [[suparagent-codebase-study-2026]] · [[anymodelbot-codebase-study-2026]]

## References

- Repository: https://github.com/Naroh091/hermes-proactive-radar @ `944f34f54f` (read 2026-12-01; nothing executed)
- Host context: https://github.com/NousResearch/hermes-agent @ `02e447952c` (`cron/`, `tools/cronjob_tools.py` only)
- Raw notes: `sources/hermes-proactive-radar-codebase-study-2026-12-01.md`
- README: `sources/hermes-proactive-radar-readme.md`
