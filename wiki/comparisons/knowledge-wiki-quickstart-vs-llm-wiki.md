---
title: Anthropic knowledge-wiki quickstart vs. Karpathy's LLM Wiki
type: comparison
created: 2026-12-03
updated: 2026-12-03
sources:
  - anthropic-knowledge-wiki-quickstart-2026.md
  - llm-wiki-karpathy-2026.md
status: complete
importance: high
tags:
  - 2026
---

# Anthropic knowledge-wiki quickstart vs. Karpathy's LLM Wiki

Both rest on the same bet: **compile the documents once into linked Markdown, then answer from what was compiled, instead of retrieving raw chunks for every question.** The two differ in who reads the wiki, who writes it, and when.

- [[llm-wiki-karpathy-2026|Karpathy's gist]] describes a personal knowledge base. A human curates the sources and browses the result in Obsidian, and one LLM maintains it source by source. This wiki is an instance of that pattern: the `/wiki` skill and `CLAUDE.md`.
- The [[knowledge-wiki-quickstart-anthropic-2026|Anthropic quickstart]] is a retrieval layer for agents. A [[dynamic-workflows|dynamic workflow]] builds it unattended from a closed corpus, and agents that pay for every line they read query it read-only.

## Side by side

| | LLM Wiki (Karpathy gist; this wiki) | Knowledge-wiki quickstart |
|---|---|---|
| Main reader | A human in Obsidian, plus the LLM when querying | Agents, one read-only session per question |
| Goal | Knowledge that builds up across a changing set of sources | Cheaper and more accurate answers to repeated questions over a corpus that changes slowly |
| Corpus | Open-ended; sources arrive one at a time | Closed and fixed; due diligence, legal discovery, product docs |
| Build | Incremental: one source at a time, with the human discussing takeaways before writing | One unattended batch run: extract → resolve → analyze → organize |
| Writers | One LLM session, sequential | Dozens of agents in parallel (25 extractors and 25 analyzers on `core`) |
| Concurrency handling | None needed | Read-back after every write, glob before creating, single-writer per-document files, and an organizer that runs alone at the end; about 5% of lines still lost on the busiest page |
| Page types | entity, concept, source summary, comparison, query | `entities/` (with `metadata.type`) plus per-document `relations/`, `metrics/` and `open_questions/` files; no source-summary pages |
| Provenance | Page level (`sources:` frontmatter, References section) | **Every fact line**: `[source: <doc> \| as-of: <date>]` |
| Time | `created` and `updated` per page | `valid_from` and `valid_to` per relation; superseded facts closed, not deleted |
| Conflicts | `> [!warning] Contradiction` callouts | `CONFLICT:` lines with both sources and dates, ranked red flags in `escalations.md`, and figures on different bases never merged |
| Gaps | Lint flags missing pages | `open_questions/` per document; a resolver agent works the top N and marks the rest `CONFIRMED UNRESOLVABLE` |
| Navigation | `index.md` catalog and `log.md` timeline; tags and Dataview; graph view | `_index.md` opening with "Where to start"; `## Current picture` atop large nodes; a `SKILL.md` that tells agents how to read the store |
| History | `log.md` and git | Memory-store versions (30-day rollback); no log file |
| Query results | Filed back into the wiki as pages (the gist's "explorations compound") | **Never written back**, because a query-time guess would become the next reader's fact; corrections go through "dreaming" against a copy of the store |
| Checks | `/wiki lint` | The platform's run records are checked against what was supposed to run, then a lint pass counts broken links, duplicate names, index coverage, stubs and size |
| Trust model | Trusted local sources | Documents are treated as untrusted: no network, file tools only, `auto` permission policy |
| Measured value | Not measured | Haiku from the wiki scores 91.9 vs. Sonnet on raw documents at 92.8, at about 1/15 the cost per answer; the build ($16–19) pays for itself after about 240 questions (Anthropic-reported) |
| Where it runs | Any coding agent with file access (Claude Code, Codex and others) | [[claude-managed-agents\|Claude Managed Agents]] (hosted beta) |

## What each could borrow

From the quickstart, this wiki could take:

- **Per-fact provenance and `as-of` dates.** These are useful wherever figures change, such as benchmark scores or prices.
- **A "Current picture" header on long pages.** It costs agent queries less than reading the whole page.
- **An `open_questions` list** and a "not in this source" rule in place of absence claims ("the paper does not report X").
- **A read-only query mode** for questions that should not be filed as pages.

From the LLM Wiki, the quickstart could take:

- **Concept and comparison pages.** The quickstart files facts about entities but writes no synthesis pages.
- **Human review per source.** The quickstart has no such step, so extraction errors surface only through analyzers, lint, or wrong answers.

## Porting the quickstart to other harnesses

The knowledge lives in portable files: the schema, the prompts and the Markdown output. The machinery is tied to Managed Agents.

| Quickstart part | Managed Agents feature | Substitute elsewhere |
|---|---|---|
| Wiki storage | Memory store, `/mnt/memory`, 100 KB per file, versioned | A local directory under git; commits stand in for memory versions |
| Read-only queries | `access: read_only` mount | A read-only mount or copy, or tool permissions that deny writes to the wiki path |
| Orchestration | Lead agent writes a dynamic workflow run limited to 4 predefined agents | [[claude-code\|Claude Code]] dynamic workflows (Workflow tool) or subagents; any fan-out/fan-in orchestrator (Agent SDK, LangGraph, a plain Python script calling the API) |
| Budget cap | Session `budget` | Not built in elsewhere; add a cost counter or run a small tier first |
| Sandbox | Cloud environment with an empty network allowlist | A container with no network, or a harness sandbox |
| Permission policy | `auto` policy per tool | The harness's permission mode or allowlist |
| Checking what ran | Platform workflow-run records | The orchestrator's own logs; check that every batch has an extractor result |

Notes on porting:

- **The prompts are mostly harness-neutral.** `analyzer_system.md` and `organizer_system.md` refer to "a JSON export of a Claude Managed Agents session" and also accept Messages API or Agent SDK logs, or plain text. Paths such as `/mnt/memory/` and `/mnt/session/uploads/` must be rewritten.
- **The concurrency rules only matter with parallel writers.** In a harness that runs extractors one after another, the read-back and merge rules become cheap insurance. In a git-backed port, per-agent branches or worktrees with a merge step could replace them.
- **The output already opens in Obsidian.** Agent Knowledge format is Markdown, YAML frontmatter and `[[wikilinks]]`. The format is the same, but the page types differ.
- **Ported into this wiki**, the pipeline would fit as a faster `/wiki ingest` batch mode for a large closed corpus. Each extractor would write per-source files, and a single organizer would then run the usual cross-reference, index and log steps. The parallel-write rules would have to be adopted too, because the current skill assumes a single writer.

## References

- [[knowledge-wiki-quickstart-anthropic-2026]]
- [[llm-wiki-karpathy-2026]]
- [[llm-wiki]]
