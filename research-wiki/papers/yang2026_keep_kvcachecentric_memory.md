---
type: paper
node_id: paper:yang2026_keep_kvcachecentric_memory
title: "KEEP: A KV-Cache-Centric Memory Management System for Efficient Embodied Planning"
authors: ["Zebin Yang", "Tong Xie", "Baotong Lu", "Shaoshan Liu", "Bo Yu", "Meng Li"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2602.23592"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:25:58Z
---

# KEEP: A KV-Cache-Centric Memory Management System for Efficient Embodied Planning

## One-line thesis
Store embodied-planning memory as KV cache grouped by update frequency, selectively recomputed via multi-hop importance, and loaded layer-balanced, to cut prefill latency without losing accuracy.

## Problem / Gap
Text-based agent memory yields very long prompts and high prefill latency, and caching its KV is undermined because frequent memory updates invalidate every cached token after the changed segment. Fixed-size-block reuse and static recomputation (EPIC, CacheBlend) either recompute too much or lose cross-attention between memories, and per-layer KV loading and recomputation are imbalanced.

## Method
KEEP groups memory segments by update frequency with a sentence encoder: static groups (unchanged for the last t=10 steps) get joint KV computation and group-level retrieval, while dynamic groups get per-segment KV and segment-level retrieval (Static-Dynamic Memory Construction). Multi-hop Memory Re-computation propagates attention-based importance from the query through memories until the relevant set stabilizes, then recomputes KV only for that set at segment granularity in the next layer. Layer-balanced Memory Loading pre-loads, during early layers, the KV of memories guaranteed not to be recomputed later, with KV kept in CPU RAM. It is implemented on vLLM (about 2.8K lines of Python) via three interfaces: load_memory, prefill_layer, importance_evaluation.

## Key Results
- ALFRED, Qwen-2.5-32B (INT4), LoTA planner: KEEP SR 45.50%, TTFT 0.635s vs CacheBlend 41.37%, 1.209s (4.13% SR improvement, 1.90× TTFT reduction); vs full recompute 45.81%, 1.213s.
- ALFRED, Qwen-2.5-14B: KEEP SR 44.30%, TTFT 0.236s vs CacheBlend 39.36%, 0.363s and full recompute 44.63%, 0.410s; with 40 retrieved segments KEEP gives 2.19× and 2.68× TTFT reduction over full recomputation on 14B and 32B.
- Ablation on ALFRED (Qwen-14B): removing static-dynamic construction gives 6.94% SR drop and 1.54× TTFT increase; removing multi-hop recomputation gives 2.52% SR drop; removing layer-balanced loading gives 1.20× TTFT increase.

## Assumptions
- Single-agent embodied planning (ALFRED, WAH-NL) where memory is structured and divisible into segments (object status, task records), with retrieval following LoTA-Bench.
- KV cache for all memory is held in slower, larger CPU RAM and loaded to GPU per query; each model runs on one NVIDIA A6000 GPU, the 32B model with INT4 weight-only quantization, and TTFT is the efficiency metric (prefill is over 90% of planning latency).
- Static/dynamic threshold t=10 steps ("a typical length of one task"), with Qwen-2.5 models only.

## Limitations / Failure Modes
- Memory storage grows linearly with the number of memory tokens (stated in Background); no eviction, compaction or deletion policy for stale KV is described (not evaluated).
- Evaluated only with a single agent on a single GPU: multi-tenant or multi-agent serving, shared KV across agents, and cross-session reuse are (not evaluated).
- Small accuracy loss remains versus full recompute (for example 44.63% to 44.30% on 14B, ALFRED), and benefits depend on the update-frequency structure of embodied memory; other agent workloads such as dialogue or coding are (not evaluated).

## Reusable Ingredients
- Update-frequency-based grouping with different KV granularity per group (static: joint KV; dynamic: per-segment KV).
- Attention-based multi-hop importance propagation to choose which memory segments to recompute, at segment rather than token granularity so only non-recomputed KV is loaded contiguously.
- Layer-balanced pre-loading pipeline exploiting that a memory not recomputed at one layer is never recomputed later.

## Open Questions
- Does the static/dynamic grouping and segment-level recomputation transfer to non-embodied agent memory (conversation or tool-use memory) with different update patterns? _Not stated in source._
- How would KEEP's per-memory KV store behave under multi-tenant serving, memory deletion or capacity limits on CPU RAM? _Not stated in source._

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
KEEP makes the agent memory layout (static vs dynamic groups, per-segment retrieval) the unit of KV-cache management inside vLLM, so memory-update frequency directly drives which KV is reused, recomputed or loaded from CPU RAM. It is a concrete memory-to-KV coupling for a single agent, but without multi-tenant governance or deletion, which is the gap a jointly governed context/memory/KV framework would address.

## Abstract (original)

> Memory-augmented Large Language Models (LLMs) have demonstrated remarkable capability for complex and long-horizon embodied planning. By keeping track of past experiences and environmental states, memory enables LLMs to maintain a global view, thereby avoiding repetitive exploration. However, existing approaches often store the memory as raw text, leading to excessively long prompts and high prefill latency. While it is possible to store and reuse the KV caches, the efficiency benefits are greatly undermined due to frequent KV cache updates. In this paper, we propose KEEP, a KV-cache-centric memory management system for efficient embodied planning. KEEP features 3 key innovations: (1) a Static-Dynamic Memory Construction algorithm that reduces KV cache recomputation by mixed-granularity memory group; (2) a Multi-hop Memory Re-computation algorithm that dynamically identifies important cross-attention among different memory groups and reconstructs memory interactions iteratively; (3) a Layer-balanced Memory Loading that eliminates unbalanced KV cache loading and cross-attention computation across different layers. Extensive experimental results have demonstrated that KEEP achieves 2.68x speedup with negligible accuracy loss compared with text-based memory methods on ALFRED dataset. Compared with the KV re-computation method CacheBlend (EuroSys'25), KEEP shows 4.13% success rate improvement and 1.90x time-to-first-token (TTFT) reduction. Our code is available on https://github.com/PKU-SEC-Lab/KEEP_Embodied_Memory.

