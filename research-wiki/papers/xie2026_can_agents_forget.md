---
type: paper
node_id: paper:xie2026_can_agents_forget
title: "Can Agents Forget When Asked? A Benchmark for Memory Unlearning in LLM Agents"
authors: ["Bofan Xie", "Chaokun Wang", "Guanchen Ge", "Songyao Wang", "Fang Niu", "Hang Zhang", "Wei Wang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2610.18052"
  doi: null
  s2: null
tags: ["agent-memory", "forgetting", "benchmark", "seed:native_memory"]
added: 2026-11-27T16:04:56Z
---

# Can Agents Forget When Asked? A Benchmark for Memory Unlearning in LLM Agents

## One-line thesis
Bemula benchmarks explicit memory unlearning across six mainstream LLM agent memory systems, revealing that none pass more than 1.5% of forget requests end to end.

## Problem / Gap
_TODO._

## Method
_TODO._

## Key Results
_TODO._

## Assumptions
_TODO._

## Limitations / Failure Modes
_TODO._

## Reusable Ingredients
_TODO._

## Open Questions
_TODO._

## Claims
_TODO._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
_TODO._

## Abstract (original)

> Long-term memory has become a core component of large language model (LLM) agents. As agents accumulate personal information over long-term use, users increasingly ask them to delete sensitive or outdated facts. A memory system should honor such requests. It should remove exactly what was requested and keep the rest of its memory intact. However, existing memory benchmarks evaluate only memory writing, retrieval, and organization, so whether agents can forget at the user's explicit request remains under-evaluated. To address this gap, we propose Bemula, the first benchmark dedicated to memory unlearning. It comprises 50 multi-session dialogue instances, 135 forget requests of six types, and 1,742 test questions. Each dialogue has a control version without the requests, so that only systems that have stored the target can earn credit for forgetting. Across the paired versions, five test suites measure storage, removal of the requested information, preservation of unrelated memories, relearning of similar facts, and resistance to extraction attacks. On Bemula, we evaluate six mainstream memory systems under three backbone LLMs, together with the Full Context LLM on two of them. The results are negative. Across all evaluated systems and backbones, no system passes more than 1.5% of forget requests end to end, and most pass none at all. These systems either leave the requested information extractable under simple attacks or delete far more than requested. Memory unlearning therefore remains an open challenge for agent memory design. We release our data and code at https://github.com/Nboxff/bemula-benchmark.

