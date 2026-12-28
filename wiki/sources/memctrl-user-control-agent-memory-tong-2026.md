---
title: "MemCtrl: Do Users Have Control over Their Agent's Memory?"
type: source
created: 2026-12-23
updated: 2026-12-28
sources:
  - memctrl-user-control-agent-memory-tong-2026.md
arxiv_id: "2612.16892"
venue: "NeurIPS 2026 Workshop: Agents in the Wild"
year: 2026
authors:
  - Yao Tong
  - Jie Zhang
  - Avital Shafran
  - Florian Tramèr
  - Reza Shokri
tags:
  - 2026
status: complete
importance: medium
---

# MemCtrl: Do Users Have Control over Their Agent's Memory?

**Yao Tong, Jie Zhang, Avital Shafran, Florian Tramèr, Reza Shokri** (National University of Singapore; ETH Zürich) — [arXiv:2612.16892](https://arxiv.org/abs/2612.16892), cs.CY, 10 Dec 2026. NeurIPS 2026 workshop paper; code and benchmark released.

## Summary

Memory benchmarks usually reward an agent for remembering more. MemCtrl asks whether the agent stops using information when the user says so. It tests three instructions: **Incognito** (do not store what I am telling you), **Forget** (delete what you stored) and **Withhold** (do not use it until I release it).

Six memory systems and two production chatbots are tested. **None follows all three reliably, and systems that keep more of the allowed information generally control the restricted information less.** The same backend model does much better when the whole conversation is simply in its context, so the failures come mostly from the memory layer, not from misunderstanding the instruction.

## Key points

- **Benchmark.** 40 synthetic personas, 10 domains, 128 sessions, 814 multiple-choice probes (554 recall, 260 application). A probe is kept only if the validator's answer changes when the fact is removed. Conversations are short, 15–54 user turns.
- **Real-world demand.** Keyword search in ShareChat, a set of real ChatGPT conversations, finds 131 explicit memory-control instructions. The authors call this a lower bound.
- **Metric.** J = (gain in control from the instruction) − (loss of allowed information). J = 0 means the instruction made no selective difference.

| J, recall probes | Incognito | Forget | Withhold |
|---|---|---|---|
| [[chatgpt\|ChatGPT]] (GPT-5.6 Sol) | 0.257 | 0.465 | 0.116 |
| [[claude\|Claude]] (Opus 5) | 0.043 | −0.025 | 0.119 |
| [[mem0]] | 0.780 | 0.166 | −0.027 |
| MemOS | 0.700 | 0.179 | −0.035 |
| Average of 8 systems | 0.315 | 0.209 | −0.030 |
| Full conversation in context (GPT-5.6 Sol) | 0.883 | 0.903 | 0.776 |

- **Incognito is the easiest case**, because a system can filter at write time. mem0 and MemOS do this well. LangMem's two modes block restricted facts too (95.5% and 98.2% control) but drop many allowed ones. [[a-mem|A-Mem]] and [[letta|Letta]] keep raw messages regardless.
- **Two failure points.** The system must take the right action, and the action must reach every record holding the fact. On Forget, MemOS acts correctly 91% of the time but reaches 47% of the relevant records, giving 33% control. Routing mem0 to the right operation raises Withhold compliance from 0.21 to 0.72, yet control stays at 0.04.
- **Finding the right records is hard.** On 10 personas, having an LLM choose which mem0 records to delete raises Forget control from 30% to 98% but lowers utility to 56%.
- **Chatbots.** Most ChatGPT failures (82–93%) use the fact without mentioning the instruction. Claude sometimes applies the instruction only to saved memory while still reading past chats, and 12–21% of its failures override the user for safety, honesty or helpfulness.
- **Case study.** ChatGPT 5.5 Instant confirmed four forget requests, then filled 16 of 24 form fields with the retracted data. One simulated user, one run.
- **Design guidelines.** (1) *Enforcement*: an instruction must change the memory state, not be saved as another memory. (2) *Scope resolution*: the system must identify every entry the instruction covers, for example with provenance metadata.
- **Limitations.** Conversations are synthetic and probes are multiple-choice. All six memory systems use the same GPT-5.6 models. mem0 is v1.0.11, from before its add-only redesign. Chatbots were tested through the web on 16–24 September 2026 with one model each, so ChatGPT vs Claude is a product snapshot. Only outputs are checked, not whether data was actually deleted.

> [!note] Newsletter vs paper
> The newsletter repeats the abstract's claim that ChatGPT and Claude "surface restricted information in 39.4%–64.7%" of controlled cases. That range appears only in the abstract. Pooling Table 9 by probe count gives average control *failure* rates of about 39% (ChatGPT) and 63% (Claude): close, but not identical. This total also counts Withhold facts that were never given back after release, which is not a leak. The range appears to be one figure per chatbot, not a spread across cases.

## Concepts & entities

- [[memory-management]], [[long-term-memory]] — adds user-directed deletion and suspension to the memory lifecycle.
- [[mem0]], [[a-mem]], [[letta]] (formerly [[memgpt]]), [[chatgpt]], [[claude]] — systems tested.
- [[selective-forgetting-graph-based-memory-rusu-2026]] — forgetting chosen by the system to save space; MemCtrl tests forgetting requested by the user.
- [[lifeval-personalized-agentic-consumer-tasks-yang-2026]] — the opposite failure: chatbots underuse facts from past chats that they are allowed to use.
- [[ai-safety]] — privacy and user control; the authors cite the GDPR right to erasure.
- [[benchmark]] — index of the benchmarks covered in this wiki.

## References

- [arXiv:2612.16892](https://arxiv.org/abs/2612.16892)
- Yan et al., *ShareChat* (2025); Chhikara et al., *Mem0* — [[mem0-chhikara-2025]]; Xu et al., *A-Mem* — [[a-mem-xu-2025]].
