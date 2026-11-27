---
type: paper
node_id: paper:chun2026_hemer_heterogeneous_memory
title: "HeMeR: Heterogeneous Memory Reconciliation for Embodied Agents via Structured KV Reuse"
authors: ["Saehun Chun", "Wonje Choi", "Jinwoo Jang", "Taeyoon Kwack", "Honguk Woo"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2611.16487"
  doi: null
  s2: null
tags: ["cross-cutting", "m-k", "embodied", "memory-kv-reconciliation"]
added: 2026-11-27T16:52:20Z
---

# HeMeR: Heterogeneous Memory Reconciliation for Embodied Agents via Structured KV Reuse

## One-line thesis
HeMeR reconciles KV states with updated embodied-agent memory (declarative, procedural, working), recomputing only KV affected by memory updates; per-step time 2.94 to 1.87 s vs MemRL.

## Problem / Gap
Heterogeneous memory modules (declarative, procedural, working) are accessed through separate interfaces, so each updated memory context is processed as a new input to the foundation model. This blocks selective KV cache reuse and forces full KV recomputation even when much of the context remains valid.

## Method
HeMeR is an inference framework that performs KV reconciliation between dynamically updated memory contexts and reusable KV states. It tracks declarative, procedural and working memory contents across action decisions, preserves KV states for unchanged contents, and reconciles only the KV states affected by memory-content updates.

## Key Results
- Real-world setting: 83.20% task success.
- Per-step inference time reduced from 2.94 to 1.87 seconds compared with MemRL, while preserving compatible KV states as task progress updates the memory context.

## Assumptions
- Many memory contents remain shared across consecutive decisions, while the required contents change with the agent's state, goal and task progress.
- Memory is organized as declarative, procedural and working memory.

## Limitations / Failure Modes
- Evaluated on ALFWorld, Habitat and real-world robotic deployments; non-embodied agent settings (not evaluated in abstract).
- Output-quality effect of reusing reconciled (not fully recomputed) KV states beyond task success (not evaluated in abstract).

## Reusable Ingredients
- Tracking memory contents per memory type across decisions to identify which KV segments are unchanged.
- Selective KV reconciliation that recomputes only the segments affected by memory updates.

## Open Questions
- How does reconciliation cost scale when memory updates are frequent or touch early positions in the context?
- Can the same reconciliation apply to memory types beyond the three listed, such as episodic or shared memory?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Directly couples memory updates to KV cache validity, an instance of the memory-to-cache coupling the brief wants a unified framework to govern. It supplies a memory-update-aware KV reuse baseline for the agent-specific KV-cache module.

## Abstract (original)

> Embodied agents make decisions by combining information from heterogeneous memory modules, including declarative memory for explicit knowledge, procedural memory for learned routines, and working memory for current observations. During interaction, the memory contents required for decision making change with the agent's state, goal, and task progress, while many contents remain shared across consecutive decisions. However, existing memory modules are typically accessed through separate interfaces, so each updated memory context is often processed as a new input to the foundation model. This prevents selective key-value (KV) cache reuse for unchanged memory contents and forces full KV cache recomputation even when much of the memory context remains valid. We introduce HeMeR, an inference framework that performs KV reconciliation between dynamically updated memory contexts and reusable KV states. HeMeR tracks declarative, procedural, and working memory contents across action decisions, preserves KV states for unchanged contents, and reconciles only the KV states affected by memory-content updates. This enables efficient and stable inference as memory contents evolve during interaction. We evaluate HeMeR on ALFWorld, Habitat, and real-world robotic deployments requiring coordinated use of heterogeneous memory contents. In the real-world setting, HeMeR achieves 83.20% task success and reduces per-step inference time from 2.94 to 1.87 seconds compared with MemRL, while preserving compatible KV states as task progress updates the memory context.

