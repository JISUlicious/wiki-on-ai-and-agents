---
title: "Claude Conjectures"
type: source
created: 2026-12-23
updated: 2026-12-23
sources:
  - claude-conjectures-anthropic-2026.md
year: 2026
authors:
  - [[anthropic]]
tags:
  - 2026
status: complete
importance: medium
---

# Claude Conjectures

**[[anthropic|Anthropic]]** (Science team) — [anthropic.com/conjectures](https://www.anthropic.com/conjectures), 17 Dec 2026, updated 18 Dec 2026. Vendor announcement, not a paper. It mentions a technical preprint and an online catalog; this page covers only the announcement.

## Summary

Anthropic ran teams of thousands of [[claude|Claude]] agents over public genome and protein-structure data for about two months. The agents produced tens of thousands of candidate findings in biology. Anthropic's scientists selected several hundred and published them as an open catalog, with up to $100 million in grants for labs that want to test them.

**These are leads, not discoveries.** Anthropic defines a conjecture as a claim with strong supporting evidence that no experiment has confirmed, and it expects some to be false or already known. It reports preliminary experimental evidence for four, all from its own lab.

## Key points

**Experimental support: four conjectures.** Anthropic calls the evidence preliminary and reports it in its own preprint. The announcement itself gives no data or controls, and no outside replication.

1. A new family of RNA-guided enzymes that cut DNA, named FRIDGE.
2. The likely role of a bacterial enzyme that has puzzled scientists for 50 years.
3. A DNA-cutting enzyme in corals.
4. Possibly the first "self-splicing" proteins described in animals.

**No experimental support reported: everything else.** The evidence is computational. Examples:

- genetic codes read four, eight or 16 letters at a time (the eight-letter case is explicitly marked untested);
- an overlooked gene active in the human brain;
- a large family of possible smell receptors in sharks;
- RNA fragments spliced back together in human cells after viral infection, with a link to autoimmune disease that Anthropic calls more speculative;
- hummingbirds lacking killer T cells.

Groups at Johns Hopkins, the Institute of Evolutionary Biology (Spain), Indiana and Chicago are in the early phase of exploring seven conjectures. Their quotes express interest; they report no results.

**How the leads were made**

- **Loose instructions.** Agents were usually told only to look for anything novel or unusual, and organized their own work.
- **Methods.** Custom sequence analyses, structure-prediction models, a protein and DNA database (mgdb), and "genome gazing": Claude reads up to 64,000 letters of raw DNA without specialist software. A structure-comparison tool, VIA-align, is released as open source.
- **Filtering.** Other agents critique a lead, check it against the literature, try to reproduce the analysis and grade its importance. Human scientists then question it. The bar is that at least one scientist on the team finds it well supported and worth testing.

**Grants.** Each accepted project gets $120,000 in cash (up to $20,000 of it for indirect costs) plus $100,000 in Claude credits, one grant per conjecture. Applicants need an academic or nonprofit affiliation and a Claude Enterprise or Team plan. Labs own their results and are asked to publish them, including null results, within six months.

**Limits of this source**

- Selection, quality judgments and all experiments so far come from the company that sells the model. The praise from Anthropic's scientists is not a measurement.
- There is no false-positive rate, no baseline (another model, standard bioinformatics tools, or human experts) and no blinded review of novelty.
- The model's contribution is not separated from that of the database, existing tools and human refinement. The useful test comes later: how many conjectures independent labs confirm.

## Concepts & entities

- [[ai-for-science]] — a large case of agents generating hypotheses, with testing left to human labs.
- [[automated-ai-research]] — similar propose, critique and reproduce loop, but in biology, where checking needs a wet lab and not just a script.
- [[discoveryrsi-recursively-learning-discover-hypotheses-zhong-2026]] — also generates life-science hypotheses, and reports blinded human ratings, which this announcement lacks.
- [[society-of-ai-scientists-ahmad-2026]] — found that text-only AI referees often miss broken papers, a reason for care with agent-only critique.
- [[accelerating-scientific-research-gemini-real-world-schmidgall-2026]] — comparable vendor work with Gemini.

## References

- [Claude Conjectures](https://www.anthropic.com/conjectures), Anthropic, 17 Dec 2026.
