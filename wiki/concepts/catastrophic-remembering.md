---
title: Catastrophic Remembering
type: concept
created: 2026-08-17
updated: 2026-12-17
sources:
  - why-does-claude-md-keep-growing-chakrabarti-2026.md
  - continualskillbench-guan-2026.md
  - what-keeps-agent-skills-from-being-reusable-zhang-2026.md
  - rehearse-confidence-cliff-autoresearch-ji-2026.md
  - memharness-memory-is-reconstructed-not-replayed-wu-2026.md
  - lost-in-compaction-side-constraint-loss-wang-2026.md
  - anthropics-claude-plugins-official-repo-2026.md
status: complete
importance: high
---

# Catastrophic Remembering

The failure mode in which an agent's accumulated context — instruction files, skill libraries, memory stores, trajectory archives — **grows without bound and degrades in value**, because adding is cheap and removing is not.

The name is [[why-does-claude-md-keep-growing-chakrabarti-2026|Chakrabarti's]], coined as the deliberate inverse of the [[continual-learning|catastrophic forgetting]] that gradient-based continual learning is organized around. The point of the inversion is that appending-based agent memory does not *escape* the forgetting problem — it trades it for a dual one.

## The mechanism

Three assumptions generate the ratchet, and the third is the load-bearing one:

1. **Additions are stochastic** — something goes wrong, an instruction gets appended.
2. **Outcomes are censored** — a later success or failure does not name the instruction responsible, so evidence for deletion never arrives.
3. **Instructions are redundant** — and this is what makes deletion *exponential*. Two instructions each covering one constraint look individually removable, but the constraint breaks if both go. Honest auditing therefore needs `O(2^|D|)` subset probes on a prompt of `|D|` instructions.

The closed form is `|D_∞| = A/(ρ̄·s) → ∞`: excess diverges **even with a completely fixed constraint set and a constant addition rate**. The task never has to change for the file to grow forever.

## The measurements, across six independent papers

| Setting | Finding | Source |
|---|---|---|
| 1,867 repos, 247,694 instruction lifetimes | agentic prompts **+226%** over their lifetime, +4.9 net instructions/commit; deletion hazard *falls* with age (log-hazard −0.032/commit) | [[why-does-claude-md-keep-growing-chakrabarti-2026]] |
| Skill libraries, 5 domains × 100 ordered subtasks | maintaining an explicit library scores **0.602 vs 0.605 for plain in-context learning** — no aggregate advantage | [[continualskillbench-guan-2026]] |
| 138,133 public skills / 20,556 repos | **89.3%** violate the spec, **91.8%** carry ≥1 defect; 67.0% have a routing defect | [[what-keeps-agent-skills-from-being-reusable-zhang-2026]] |
| Self-improving research loop | dumping full history scores **70.8%** vs **83.5%** for candidate-relevant retrieval *from the same store* | [[rehearse-confidence-cliff-autoresearch-ji-2026]] |
| ALFWorld agent memory | verbatim replay ([[mem0]]-style) lands **22–24 points below plain GRPO** — replay is actively destructive | [[memharness-memory-is-reconstructed-not-replayed-wu-2026]] |
| Context compaction | compactors retain only **17%** of session constraints; some retain **0.0%** | [[lost-in-compaction-side-constraint-loss-wang-2026]] |

The convergence matters more than any single number: six papers, six different substrates — instruction files, skill libraries, judge memory, episodic memory, compaction — reaching the same conclusion. **Accumulation is not compounding.**

## Two counter-intuitive corollaries

**Better models ratchet harder.** Uncommented excess *worsens* with maintainer capability, +67.7% → +571.9% across three capability tiers. A more competent agent generates more plausible-looking instructions to append, and is no better at deleting them.

**Rewriting does not fix it.** A wholesale rewrite resets the file's size but not its growth rate — measured *accelerating* afterwards, 4.9%/commit versus 4.1% before. The ratchet survives the bulldoze.

## The proposed fixes, and what they have in common

- **Comments** — prompt comments in the ordinary software-engineering sense, stripped by the harness before the executor sees them, carrying the *rationale* that assumption 2 destroys. Removes 99.3% of excess instructions in a verifiable inverted-IFEval world. Critically, comments recording attempts **without outcomes are worse than no comment at all** (+70.0%).
- **Retrieval instead of replay** — [[rehearse-confidence-cliff-autoresearch-ji-2026|Rehearse]]'s focused store and [[memharness-memory-is-reconstructed-not-replayed-wu-2026|MemHarness]]'s reconstruct-or-reject policy both beat dumping the same underlying archive.
- **A dedicated extractor beside the compactor** — pushes constraint retention from 17% past 90%, which the authors argue requires *architectural separation*, not better prompts.

Every one of these restores the deleted information — rationale, relevance, or explicit constraint status — rather than trying to append more carefully. That is the through-line: the ratchet is caused by missing provenance, so the fix is to supply provenance.

**Contradiction is a separate failure from staleness.** Claude Code's own memory docs (2026-11-18 snapshot) warn that when two instructions contradict, "Claude may pick one arbitrarily". That holds across nested `CLAUDE.md` files, `.claude/rules/`, and user versus project rules. The docs' fix is `/doctor prompt-audit`, which reports outdated instructions, broken references and files that contradict each other. Anthropic's `claude-md-management` plugin ([[anthropics-claude-plugins-official-repo-2026]]) checks whether a file is complete and current, but not whether it contradicts itself. It also leans toward adding rules. Every installed [[claude-code-plugins|plugin]] adds more instructions to the same context.

> [!warning] Scope
> [[why-does-claude-md-keep-growing-chakrabarti-2026|Chakrabarti]] explicitly leaves open whether catastrophic remembering reaches system prompts or [[agent-skills|agent skill files]]; the 1,867-repo measurement is of agentic README/instruction files. [[continualskillbench-guan-2026|ContinualSkillBench]] and [[what-keeps-agent-skills-from-being-reusable-zhang-2026|Zhang et al.]] supply the skill-file evidence separately. Note also that neither disputes that *curated* skills help — the finding is about self-generated accumulation.

## Related

- [[continual-learning]] — the dual failure mode, and why the inversion is the point.
- [[agentic-context-engineering]] — prescribes append-mostly playbooks; see the Contradiction callout there.
- [[self-improving-agent]] — the "monotonic compounding" claim this concept directly attacks.
- [[skill-library]] · [[agent-skills]] · [[skill-md-format]] · [[memory-management]] · [[memory-consolidation]] · [[context-assembly]]
- [[prompt-compression]] · [[virtual-context]] — the compaction side.

## References

- [[why-does-claude-md-keep-growing-chakrabarti-2026]] · [[continualskillbench-guan-2026]] · [[what-keeps-agent-skills-from-being-reusable-zhang-2026]] · [[rehearse-confidence-cliff-autoresearch-ji-2026]] · [[memharness-memory-is-reconstructed-not-replayed-wu-2026]] · [[lost-in-compaction-side-constraint-loss-wang-2026]]

## Related 2026 sources

- [[j-space-cognition-suite]] — a slot-based counter-design in the wild: a fixed-capacity hub with explicit swap, one next action replaced rather than appended, questions closed against a recorded checkpoint
- [[meta-n-recursive-self-improvement-emergent-depth-kim-2026]] — **a counter-example worth holding onto**: a monotonically growing archive that does *not* ratchet, because it is read **selectively** (weighted sampling plus best-rival-trace only) and every entry carries an executed score. That breaks assumption 2 — outcomes are not censored — which is exactly the load-bearing one.
- [[wikiskill-compiling-agent-experience-tang-2026]] — the same escape by a different route: the wiki grows without deletion (the authors state it "lacks an automated mechanism to prune"), but `skill-impact.md` is written **programmatically by the harness** with diff, validation score and an Accepted/Rejected label — the outcome-grounded provenance Chakrabarti identifies as the fix. Its structural insight is separating the **unbounded store** from the **bounded context surface**: skills stay 45–143 lines and are all the inference agent reads. Measured, not lucky — giving the inference agent wiki access *costs* 2.8 points.
- [[prime-agent-self-improving-rlm-harness-karten-2026]] — the opposite: entries support create/read/update/**delete** by design, but garbage collection operates a tier below the harness store, the event history is append-only, and **nothing about store growth is measured**.
- [[skill-state-scalable-long-horizon-agent-skills-badhe-2026]] — the engineered counter — but by **eager, irreversible, write-time deletion**, which is the opposite of the provenance fix this page identifies. It converts unbounded growth with unsafe deletion into *bounded* growth with lossy writes: the ratchet never starts, but the paper's own limitations concede the censored-outcome problem is relocated, not solved, and its dominant open-weight failure is **premature state overwrite at 68%**
- [[ai-native-sdlc]] — the new maintenance burden an AI-native lifecycle takes on — and better models ratchet harder
- [[ai-enabled-cyber-operations]] — an adversarial instance of the outcome-grounded escape: threat actors' exploit-research skills keep a ledger of "confirmed dead ends never to retry" — memory that records outcomes, not only rationale, which is the property this page identifies as the fix
- [[building-an-ai-native-sdlc-plugin]] — a CLAUDE.md outcome ledger as plugin parts: a hook that rejects instructions without an id and a reason, and a report-only curation skill that lists instructions with no recorded outcome
- [[procedural-graphs-self-evolving-execution-structures-lu-2026]] — an engineered instance of the outcome-grounded fix: every graph edit, deletions included, must hold on held-out validation before it is kept, and rejected edits are filed with their scores. Caveat: that rejection log itself grows without bound and is fed whole to the refiner
- [[continual-learning-mechanisms-compose-long-horizon-memorization-zhang-2026]] — the gradient-based side of the dual: composing replay, self-distillation and synaptic intelligence with merged LoRA lifts retention over 100 tasks from 1.2% to 34.9%, but forgetting is slowed, not stopped, and general capability collapses from about 69% to 13%
- [[residual-vector-reconstruction-long-context-recall-ryu-2026]] — a memory design where deletion is cheap and local by construction — each fact is one external key and residual, and removing it provably leaves the rest unchanged in a 64-fact test
