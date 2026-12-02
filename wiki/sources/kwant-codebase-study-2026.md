---
title: "kwant codebase study (alexsergivan/kwant @ fd2e5ff, December 2026)"
type: source
created: 2026-12-02
updated: 2026-12-02
sources:
  - kwant-codebase-study-2026-12-01.md
year: 2026
url: https://github.com/alexsergivan/kwant
status: complete
importance: medium
tags:
  - 2026
---

# kwant codebase study (December 2026)

Read on 2026-12-01 from [alexsergivan/kwant](https://github.com/alexsergivan/kwant) at commit `fd2e5ff` (version `0.10.2`; last push 2026-12-01). Rust sources and repo docs were read; the React frontend and several subsystems were skipped. Nothing was installed, built or run, so this page records what the code says, not how well it works. Raw notes with file paths: `sources/kwant-codebase-study-2026-12-01.md`.

## Summary

kwant (binary `kwnt`) is a single self-hosted Rust binary that runs a team of AI bots ("kwants"), each with a role, a persona ("soul"), a model and a folder. It bills itself as an open-source alternative to [[grok-bot|Grok Bot]], [[claude-duet|Claude Duet]] and [[openai-dots|OpenAI Dots]]. It is closest to Grok Bot's team model (bots hand work to each other, run on schedules and while the person is away), but it reshapes it around a **Mission board** whose cards become **Verified** only when kwant itself runs a check. A bot saying it is done does not count.

Scale: ~319k lines of Rust in 468 files (Tokio, Axum, sqlx/SQLite) plus ~165k lines of embedded React; AGPL-3.0 with a commercial licence option; 699 stars and 76 forks at read time. Comments are dense and cite internal decision IDs and design contracts that are not in the repo, and they name owners and decision-makers whose status (human contributors or agent personas) the code does not state.

## Architecture

| Area | What the code does |
|---|---|
| **Process model** | One Rust server (`kwnt serve`, also embedded in a Tauri desktop app) with a local Python router model, **Laya**, managed as a sidecar. Docker Compose adds a browser service. SQLite in WAL mode with ~160 tables; a `SpaceId` type makes un-scoped queries fail to compile. Loopback access without a token requires a loopback Host header and no forwarding headers (a DNS-rebinding defence). No telemetry. |
| **Model loop** | A `Driver` trait. `CliDriver` shells out to the user's own [[claude-code\|Claude Code]], [[openai-codex\|Codex]] or Grok CLI, optionally per account profile. `ApiDriver` runs kwant's own tool loop for Anthropic, OpenAI-compatible and Ollama endpoints, with a call cap, aging of old tool results and deferred tool lists ([[tool-search]]). Engines are probed at startup; API is preferred when a key works. |
| **Turn control** | Up to 3 concurrent turns per bot and 6 globally, queued FIFO, never refused. Multi-account failover moves a turn to the next account when usage runs out; a usage-limited turn is parked and rerun at reset. A turn cut off by restart resumes once, but outward steps (send, pay, push, deploy) are not re-run. |
| **Scheduler** | **One loop drives almost everything**: it sleeps until the next due item (max 30 s) and runs ten steps in order (routines, check-backs, budget release, parked turns, expiring approval cards, waiting reminders, work ahead, idea jar, mission runner, goal remediation), each stamped on a heartbeat that names the step it stalled on. Routines support once, daily, weekly, interval (5-minute floor), monthly and cron, time-zone aware; missed runs are skipped, never replayed. |
| **Proactivity** | Deterministic first: "still working" check-backs after 15 min and one waiting reminder after 24 h, both with no model turn. **Work ahead**: after 2 quiet hours a lead gets one hidden turn for reversible next steps only (never send, pay, contact, delete or sign in), with a `[NOTHING]` escape, a 3-per-space daily cap and a 60k-token cap. An idea-jar turn runs with no tools. **Goals** are typed predicates (no regex, no shell) checked on a schedule that notify only on state change. |
| **Inbox watching** | A "Loose Ends" scanner reads kwant threads, a **read-only IMAP** mailbox (never stores, moves or appends) and GitHub issues/PRs, applies plain rules such as "you wrote last and nobody answered", and drafts replies it never sends. |
| **Sandbox** | Two computer modes. **Local** (macOS default) uses the person's Chrome with a kwant-only profile and per-command approval for host shell. **Vm** (default elsewhere) is Docker: one executor container **per team**, plus a shared browser service with isolated CDP contexts per bot or team. An opt-in Linux-only mode runs Claude turns in a per-bot container with no network, reaching Anthropic only through a Unix-socket credential broker. Folder rules refuse sharing the home directory, SSH keys, agent config folders or the Docker socket. |
| **Browser** | A 3.2k-line CDP controller; per-bot domain allow/block lists enforced on navigations; Google/Microsoft/Apple sign-ins moved to a windowed local Chrome; a human-step tool holds the browser for sign-in or CAPTCHA. **Cited reads**: a quoted passage must appear on the page exactly once, and kwant returns a text-fragment link. |
| **Credentials** | Saved site passwords in AES-256-GCM files or Bitwarden; the agent-VM broker injects the real API key only for allow-listed `(method, path)` pairs, with a per-turn cap. |
| **Memory** | Per-bot memories and pinned instructions; hybrid recall over SQLite FTS5 [[bm25]] plus embeddings fused by reciprocal rank, keyword-only when no embedding provider exists. |
| **Notifications** | SSE, an optional https webhook, Web Push and a paired Telegram chat; aggregated "While you were away" and Review-inbox views with server-computed one-tap decisions. |

## Approval gate

- Modes `ask`, `smart` (ask only when risky; default for new spaces) and `off`, per space with per-bot override. Bots never change it, and the setting lives outside exports so an imported bundle cannot switch approvals off.
- `smart` relies on a 2.6k-line **shell-risk parser** that normalises quoting tricks and allows a command only if it stays in the folder and reaches no network, account, publish step or system; it fails closed on `$`, backticks, subshells, heredocs and unknown programs. Fetches to private addresses are caught with WHATWG URL parsing.
- **Floors** that always ask, even in `off` and despite "always allow": payment (including a checkout behind a plain Continue button), production (push to the watched branch, force-push, deploy, data destruction) and home security (locks, doors, garage, alarms).
- **Flight School** tiers per bot and task class (`observe` < `sandbox` < `act`): a tier can add a card, never remove one, and workspace writes in `sandbox` are free only when a checkpoint exists. Only the person grants tier raises.
- Anti-nag: after a Deny, calls of the same family are refused silently until the person writes again; identical failing calls are stopped.
- Person-only HTTP routes (bot tokens refused) cover verifying tasks, approvals, secrets, sign-ins, MCP installs and deleting bots. Daily token/dollar stops and monthly per-bot budgets are checked before a turn takes a slot.
- Claude CLI built-ins map to the policy through `--permission-prompt-tool`; Codex goes through kwant's MCP gateway. Engines whose tools kwant cannot see are marked un-gateable.

## The Verified mechanism

All work (planned tasks, hand-offs, routine runs, loose ends, work-ahead runs) becomes rows in one `tasks` table. A task is verified only when every required, approved and fresh check passes and **at least one check was run by someone other than the owner**. Check kinds are command exit code, HTTP status/text, file exists/contains/SHA-256, peer review and person. **SQLite triggers** abort any update to `verified` that lacks such a check, make task events append-only and verified tasks terminal, so even a stray UPDATE cannot self-verify.

A Verifier reads a clean copy of the last run and prefers a model from a **different family** than the author's. Its steps are contract, reproduce, mutation (flipping operators on changed lines to see whether tests notice), attack, scope and open issues; a high finding fails the task, a medium one goes to the person. Scope violations come from diffing before/after checkpoints. A Swarm Auditor adds a teammate challenge for high-impact tasks, and a CSV receipts export records who verified what with which evidence. This is a structural take on the [[verifier]] idea rather than a prompt-level one.

## Learning

Lessons from a bot's failed tasks and the person's send-backs are rendered into its prompt on read and never stored, so a bot cannot edit them (1 in 5 turns skip them for measurement). Answered choice cards become "how the person usually decides" notes; reactions and "wrong bot?" feedback teach the router. A Truth Ledger mirrors memories into facts by SQL trigger, marks notes from tainted turns as proposed, and opens disputes on contradictions. Skills are bot-proposed and person-approved; a Skill Foundry drafts one after at least 3 verified tasks of a class at 70% or more verified.

"Routines learned by watching" here means a deterministic, model-free miner over the person's repeated **board tasks** (habit and follow-up-chain detection), offered as Accept/Dismiss cards and off by default.

## Gaps vs Grok Bot / OpenAI Dots

- No per-bot VM: one Docker executor per team and a shared browser service; Codex and Grok CLIs and their own tools still run on the host.
- Local mode is the macOS default, so bots use the person's machine with approvals rather than their own cloud computer.
- No learning from screen or browser activity.
- No email or calendar write connectors; IMAP and GitHub are read-only by design, outbound is Telegram plus whatever MCP or Composio servers the person installs.
- Design contracts cited in comments are missing from the repo.

## Maturity

699 stars, 76 forks; version 0.10.2; time-zone/DST tests and SQLite trigger backstops are described in code. The Mission board reports "false successes" and cost per verified result. Nothing was executed for this study.

## Notable quote

> "a task is verified only by a passing check that is not its owner's" — SQLite trigger comment

## Concepts & entities

[[grok-bot]] · [[claude-duet]] · [[openai-dots]] · [[meta-muse]] · [[always-on-agent]] · [[openclaw]] · [[hermes-agent]] · [[claude-code]] · [[openai-codex]] · [[mcp]] · [[tool-search]] · [[computer-use-agent]] · [[prompt-injection]] · [[indirect-prompt-injection]] · [[verifier]] · [[plan-execute-verify-loop]] · [[bm25]] · [[agent-skills]] · [[subagents]] · [[openduet-codebase-study-2026]] · [[rakazo-codebase-study-2026]] · [[openmausbot-codebase-study-2026]]

## References

- Repository: https://github.com/alexsergivan/kwant @ `fd2e5ff` (read 2026-12-01; nothing executed)
- Raw notes: `sources/kwant-codebase-study-2026-12-01.md`
