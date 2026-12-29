---
title: One-Shot Prompt Claims
type: concept
created: 2026-12-29
updated: 2026-12-29
sources:
  - claude-of-duty-repo-shumer-2026.md
  - starfall-repo-luan-2026.md
  - vibe-game-development-willison-2026.md
  - run-long-horizon-tasks-with-codex-openai-2026.md
  - design-desk-repo-openai-2026.md
  - harness-design-long-running-apps-rajasekaran-2026.md
  - fable52-fps-repro-wquguru-2026.md
  - 1shotbench-one-shot-prompt-reproducibility-li-2026.md
  - asuka-bench-underspecified-intent-wang-2026.md
status: complete
importance: medium
---

# One-Shot Prompt Claims

A **one-shot prompt claim** says that an agent built something impressive, usually a game or an app, from a single prompt. The posts travel widely; the prompts often do not. This page collects cases where the original could be found and asks how much of the result the prompt explains.

**Short answer:** the published prompts are mostly ordinary, from one sentence to about 1,200 words. "One prompt" usually means one *human message*, followed by hours of agent work, self-checking and cost.

> [!note] How evidence is marked
> **Original** means the prompt was read in the creator's repository or post. **Secondary** means it was seen only through someone else's account. **Inference** marks this wiki's own reading. Posts on X and Reddit were not opened. Checked 2026-12-29.

## Cases

| Case | Prompt status | What the prompt says | Was it really one prompt? |
|---|---|---|---|
| [[claude-of-duty-repo-shumer-2026\|Claude of Duty]] (Jul 2026) | Original, 149 words | AAA shooter; subagents; harsh critic; loop until it wins a blind comparison | One human message is claimed. Many critic rounds followed, and the creator stopped the run. No log. |
| [[starfall-repo-luan-2026\|Starfall]] (Jul 2026) | Original, 5 paragraphs | The same recipe for a space strategy game, plus scope and rendering advice | One prompt is claimed; about $633 for the first run. Later prompting is not described. |
| [[vibe-game-development-willison-2026\|Tree Appreciator]] (Oct 2026) | Original, about 40 words | Name, mechanic, and think hard about fun and beauty | Yes, by the author's account. |
| [[design-desk-long-horizon-codex-choi-2026\|Design Desk]] (Feb 2026) | Original, 1,174 words, plus a runbook | Full specification, milestones, checks, completion criteria | No. Several files guided a 25-hour run. |
| [[harness-design-long-running-apps-rajasekaran-2026\|Retro game maker]] (Mar 2026) | Original, one sentence | A product and four features | One sentence from the user, with a human-designed planner, builder and evaluator behind it. |
| Saltline (Nov 2026) | Secondary, via [[fable52-fps-repro-wquguru-2026\|a re-run]] | Near-AAA shooter, but tiny in scope | One prompt is claimed; about 8 hours and $550. The current version reportedly had [about two more hours of work](https://saltline.wiki/claude-fable-5-2/) (fan site). |
| CRASHTERRA (late 2026) | Not found | — | One prompt and 2 h 40 min, according to [a community list](https://github.com/fengyiqicoder/awesome-fable-5.2/blob/main/all/games.md). |
| Anthropic's C compiler (Feb 2026) | Not published | A goal and an instruction to keep going, as described by its author | No. [Nearly 2,000 sessions, two weeks, just under $20,000](https://www.anthropic.com/engineering/building-c-compiler), with human-built tests. |
| Cursor's browser (Jan 2026) | Not published | — | No. [Many agents for about a week](https://cursor.com/blog/scaling-agents). |

## What the evidence says

- **The surrounding system changes the result.** With an identical sentence, a single agent took 20 minutes and $9 and its core feature failed. A three-agent harness took 6 hours and $200 and did clearly better ([[harness-design-long-running-apps-rajasekaran-2026]]).
- **The same sentence gives different products.** A re-run of the Saltline wording made a different game in 41 minutes for the equivalent of $15.96 ([[fable52-fps-repro-wquguru-2026]]).
- **Success can repeat while cost does not.** With a detailed specification, 22 of 24 runs passed every check, but on the easier tasks cost varied more than 50× ([[1shotbench-one-shot-prompt-reproducibility-li-2026]]).
- **Vague first tries fall short, and feedback closes the gap.** The best setup went from 56.6% to 90.1% over three rounds. All six models compared ended above their own single-round score on a full specification ([[asuka-bench-underspecified-intent-wang-2026]]).
- **Impressive is not the same as goal met.** Claude of Duty's critics scored it 5.05 out of 10 and always preferred the real game.

## What the published prompts share

**Observed**
- No common length.
- The game prompts describe the quality wanted, not the implementation. Technical direction is mostly the choice of Three.js.
- The two critic-loop prompts set a comparison target and separate the builder from the judge.
- The long specification does the reverse: it lists features, acceptance checks and commands.

**Inference: worth trying**
1. Keep the scope small and the quality bar high.
2. Give the agent something to compare against, and a different agent to judge.
3. Give it a way to see its own output, such as screenshots or tests.
4. Replace "until it is perfect" with pass conditions and a spending cap.
5. For work that must be right, write a specification with checks.
6. Do not split tightly coupled work. In Claude of Duty one sequential pass gained more than three parallel rounds.

## Questions to ask of a new claim

- Is the exact prompt public, along with system prompts, rule files and skills?
- Is there a session log, or only a finished repository?
- How many attempts were discarded?
- What did it cost, and who judged the result?

## Limits of this page

The cases were chosen because they were visible, and most are browser games. Failed attempts are rarely shared, so nothing here estimates a success rate. Creators' own figures were not independently verified.

## Related

- [[coding-agent]] · [[agentic-harness-engineering]] · [[plan-execute-verify-loop]] · [[verifier]] · [[llm-as-a-judge]]
- [[ralph-loop]] · [[ultracode]] · [[prompt-engineering]] · [[harness-vs-model-attribution]]
- [[ai-coding-perception-gap]] · [[false-success]] — other gaps between how AI-built work looks and how it measures.

## References

- [[claude-of-duty-repo-shumer-2026]]
- [[starfall-repo-luan-2026]]
- [[vibe-game-development-willison-2026]]
- [[design-desk-long-horizon-codex-choi-2026]]
- [[harness-design-long-running-apps-rajasekaran-2026]]
- [[fable52-fps-repro-wquguru-2026]]
- [[1shotbench-one-shot-prompt-reproducibility-li-2026]]
- [[asuka-bench-underspecified-intent-wang-2026]]
