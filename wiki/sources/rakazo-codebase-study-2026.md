---
title: "Rakazo codebase study (elie222/rakazo @ 3afcb2d1e8, December 2026)"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - rakazo-codebase-study-2026-12-01.md
year: 2026
url: https://github.com/elie222/rakazo
status: complete
importance: medium
tags:
  - 2026
---

# Rakazo codebase study (December 2026)

Read on 2026-12-01 from [elie222/rakazo](https://github.com/elie222/rakazo) at commit `3afcb2d1e8` (2026-12-01; latest changelog release `0.16.0`, 2026-11-24). Source files plus `AGENTS.md`, `VISION.md`, `PRODUCT.md` and `NOTICE` were read. Nothing was installed, built or run, so this page records what the code says, not how well it works. Raw notes with file paths: `sources/rakazo-codebase-study-2026-12-01.md`.

## Summary

Rakazo is an open-source, self-hosted clone of [[grok-bot|Grok Bot]]: a fleet of bots, each with its own thread, cloud computer and memory, plus routines, team chat and group handoffs. Its README also pitches it as an alternative to [[meta-muse|Meta Muse]], [[openai-dots|OpenAI Dots]], [[openclaw|OpenClaw]], [[hermes-agent|Hermes Agent]] and [[claude-duet|Claude Duet]]. It follows Grok Bot's feature set fairly faithfully (per-bot computers, bots spawning bots, routines, teach-by-demonstration), but the "chief of staff" is only a prompt convention.

It is the second most adopted of the clones studied in December 2026, behind [[openmausbot-codebase-study-2026|OpenMausBot]]: 10,492 stars and 1,873 forks at read time, created 2026-08-13, with near-daily releases. The codebase is a strict hexagonal TypeScript monorepo (Turbo, pnpm, Node 24+): `apps/` has api, worker, web, Electron desktop, Expo mobile and CLI; `packages/adapters` holds every vendor integration and the run engine. Vendor names are banned outside `providers/`, and contributor checks enforce a 1,000-line file cap.

The agent loop is outsourced to the third-party Pi library ([[pi-mono]]), while [[claude-code|Claude Code]], OpenCode and Antigravity can be wrapped as "model providers" with their own tools, memory, compaction and instructions switched off. Rakazo keeps conversation, compaction, memory and instructions, so the brain is swappable.

## Architecture

| Area | What the code does |
|---|---|
| **Process model** | Compose services `postgres`, `migrate`, `api` (oRPC), `worker` (job runner), `web`, a privileged `supervisor` that alone owns Docker, and a `computer` image. Optional Tailscale and an updater. A 2 vCPU / 4 GB VPS is the recommended always-on host; a hosted SaaS also exists. |
| **Run executor** | `continueRun` claims a lease-fenced run attempt, holds it with a heartbeat, assembles the turn, runs the model turn, and finalizes through one fenced path. Turn checkpoints let a run yield and survive approval waits and worker restarts. |
| **Model loop** | `PiAgentRuntime` wraps Pi's `Agent`. A **computer mode** splits work between the main model and a separate computer-use model via `enter_computer_mode` / `leave_computer_mode`. Background history compaction runs as a job (window and batch of 50). |
| **Model backends** | Pi's provider catalog, an OpenAI-compatible provider, subscription OAuth (ChatGPT/Codex, GitHub Copilot, xAI, Anthropic), the Claude Code CLI as a stream-json model, OpenCode and Antigravity over [[acp\|ACP]] with all their own tools denied. Cursor and T3 Code cloud agents are tools, not the brain. |
| **Scheduler / triggers** | Graphile Worker on the same Postgres, with 32 job types (`run.continue`, `routine.wakeup`, `approval.expire`, `team_chat.ambient`, `computer.sleep` …). Routines are "scheduled prompts": cron arrays or one-shots, plus event triggers (webhook, GitHub, chat message, inbound email to a bot-claimed address). |
| **Watches** | Change triggers over files, command, tool, HTTP or MCP, every 5–1440 minutes. A watch wakes the bot only when tracked fields changed, and appends a "what changed" note. Watch tools must be read-only; MCP event payloads are tagged untrusted. |
| **Initiative** | A daily check-in reviews stale scratchpad items, may only `ask_user`, and defaults to no response; it backs off 7 days after a failure. Team-chat ambient listening uses a low-cost engagement judge where silence is the default, debounced by a Postgres advisory lock. |
| **Sandbox / computer** | `SandboxProvider` interface with 17 providers (Docker, E2B, Daytona, Kubernetes, local VM, DigitalOcean, Railway, Alibaba Wuying …). The desktop image runs Xvfb, x11vnc, fluxbox and Chromium. Team computers share files and a canonical browser identity with one live desktop per active bot; private computers isolate everything. One actor per screen via a control lease, with takeover. |
| **Shell policy** | The shell inside the bot's computer is trusted. A narrow guard only refuses killing shared desktop processes, service control and writes to shared browser profiles. |
| **Browser** | Chromium on the bot desktop, plus a protected https-only headless browser with a Unix-socket egress relay, a seccomp profile and a 10-step cap per call. |
| **Credentials** | `request_secret` and a vault (Infisical, AWS KMS options); human-only steps (sign-in, CAPTCHA, passkey, payment) are handed to the person, and the bot continues after "Done". Per-Space content encryption and row-level security wrap the Prisma client. |
| **Memory** | Default `MarkdownMemoryStore` in Postgres with plain substring search (no embeddings). Optional semantic providers: Hindsight, Honcho, Mnemoverse, Serenity, Supermemory. Isolated vs shared scopes; a scratchpad holds open loops. |
| **Channels** | Slack, Teams, Telegram, WhatsApp, Lark, iMessage (Photon, Sendblue), per-bot email, voice providers, `call_user` that rings the user's own devices via APNs VoIP, Recall meeting bots, iOS widgets and an Apple Watch app. |

## Approval gate

- Three modes: `ask`, `auto` and `never`. `planActionGate` returns ask, allow, judge or deny. Block rules deny in every mode; purchases and mandatory tools always ask under ask/auto; new destinations go to review; consequential calls go to an LLM **judge** in auto mode, and a **judge error fails closed** to ask.
- The judge ([[llm-as-a-judge]]) uses narrow per-case rubrics (new site, memory write, routine write, instructions write) and judges on the owner's words only, never tool results. Lasting writes are reviewed because planted text would act as a standing order.
- Taint tracking marks a run once outside text (pages, files, connector data, screen, other bots) entered it; under "never ask", steerable calls are still denied.
- Unattended approval cards expire after 30 minutes; webhook-started runs gate every built-in not on a safe list; denied calls are not retried.
- Some tools (claiming an email address, connecting to another person's agent, setting child instructions) are never auto-reviewed or standing-allowed. Purchases are exempt only because the Stripe Link wallet approves each one itself.

## Multi-bot coordination

Fleet tools let a bot `spawn_bot` (a full peer with its own thread, screen and memory), `run_subagent` asynchronously, `message_bot` with typed intents, `handoff_to_bot` and `post_to_group`. Group chats route by mention or reply target; a message naming nobody wakes everyone with permission to stay silent. Cross-owner agent connections need the other owner's approval. Delegation never grants extra authority.

## Learning by watching

The Grok Bot "routines learned by watching" analogue is a **teach-by-demonstration** session: the user's input on the bot's computer is recorded under a control lease, and a deterministic builder turns events and snapshots into a plain-language playbook, redacting typed text marked sensitive. It is a text skill, not a learned model.

## Gaps vs Grok Bot

- No chief-of-staff runtime role; the phrase appears only in eval fixtures.
- No vector memory by default; semantic memory needs a third-party provider.
- No PSTN calls or Twilio SMS; calls ring the user's own app devices.
- No explicit learning-from-feedback loop (ratings or corrections into memory).
- Not read: web/mobile UI, the alpha Exact client, billing, meetings internals and the supervisor's network isolation.

## Maturity

10,492 stars, 1,873 forks; Apache-2.0; 163 Prisma models over 361 migrations; adapter conformance tests, a scripted offline runtime for evals, and evals required for prompt changes. Nothing was executed for this study.

## Notable quote

> "Rakazo owns the conversation, its compaction, memory and instructions" — comment on the Claude Code CLI bridge

## Concepts & entities

[[grok-bot]] · [[always-on-agent]] · [[meta-muse]] · [[openai-dots]] · [[claude-duet]] · [[openclaw]] · [[hermes-agent]] · [[pi-mono]] · [[claude-code]] · [[opencode]] · [[cursor]] · [[acp]] · [[mcp]] · [[computer-use-agent]] · [[prompt-injection]] · [[indirect-prompt-injection]] · [[llm-as-a-judge]] · [[subagents]] · [[agent-skills]] · [[skill-md-format]] · [[context-compaction]] · [[openmausbot-codebase-study-2026]] · [[openduet-codebase-study-2026]] · [[kwant-codebase-study-2026]]

## References

- Repository: https://github.com/elie222/rakazo @ `3afcb2d1e8` (read 2026-12-01; nothing executed)
- Raw notes: `sources/rakazo-codebase-study-2026-12-01.md`
