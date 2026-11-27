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
Existing memory benchmarks evaluate only memory writing, retrieval and organization, so whether agents can forget at the user's explicit request remains under-evaluated. A memory system should remove exactly what was requested and keep the rest intact.

## Method
Bemula comprises 50 multi-session dialogue instances, 135 forget requests of six types, and 1,742 test questions. Each dialogue has a control version without the requests, so only systems that stored the target earn forgetting credit. Five test suites measure storage, removal of the requested information, preservation of unrelated memories, relearning of similar facts, and resistance to extraction attacks.

## Key Results
- Six mainstream memory systems under three backbone LLMs (plus the Full Context LLM on two of them): no system passes more than 1.5% of forget requests end to end, and most pass none at all.
- Systems either leave the requested information extractable under simple attacks or delete far more than requested.

## Assumptions
- A forget request should delete exactly the requested information and preserve unrelated memories.
- Credit for forgetting is valid only when the control (no-request) version shows the target was stored.

## Limitations / Failure Modes
- Scope is dialogue-based memory systems; unlearning of KV-cache or context-level residue (not evaluated in abstract).
- Benchmark is small (50 dialogue instances, 135 forget requests); no unlearning method is proposed, only evaluation.

## Reusable Ingredients
- Paired control dialogues that isolate forgetting from never-stored information.
- Five-suite protocol: storage, removal, preservation, relearning, extraction-attack resistance.
- Six forget-request types as a taxonomy for deletion requirements.

## Open Questions
- How can memory designs delete exactly the requested content without over-deleting or leaving it extractable?
- Does forgetting at the memory layer propagate to derived artifacts such as cached KV states?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Provides evidence and an evaluation protocol for the deletion/forgetting gap in agent memory management, a requirement a joint context-memory-cache framework must meet. It motivates comparing with cache-level exact deletion approaches.

## Abstract (original)

> Long-term memory has become a core component of large language model (LLM) agents. As agents accumulate personal information over long-term use, users increasingly ask them to delete sensitive or outdated facts. A memory system should honor such requests. It should remove exactly what was requested and keep the rest of its memory intact. However, existing memory benchmarks evaluate only memory writing, retrieval, and organization, so whether agents can forget at the user's explicit request remains under-evaluated. To address this gap, we propose Bemula, the first benchmark dedicated to memory unlearning. It comprises 50 multi-session dialogue instances, 135 forget requests of six types, and 1,742 test questions. Each dialogue has a control version without the requests, so that only systems that have stored the target can earn credit for forgetting. Across the paired versions, five test suites measure storage, removal of the requested information, preservation of unrelated memories, relearning of similar facts, and resistance to extraction attacks. On Bemula, we evaluate six mainstream memory systems under three backbone LLMs, together with the Full Context LLM on two of them. The results are negative. Across all evaluated systems and backbones, no system passes more than 1.5% of forget requests end to end, and most pass none at all. These systems either leave the requested information extractable under simple attacks or delete far more than requested. Memory unlearning therefore remains an open challenge for agent memory design. We release our data and code at https://github.com/Nboxff/bemula-benchmark.

