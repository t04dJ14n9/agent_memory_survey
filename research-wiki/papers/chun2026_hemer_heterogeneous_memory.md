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

> Embodied agents make decisions by combining information from heterogeneous memory modules, including declarative memory for explicit knowledge, procedural memory for learned routines, and working memory for current observations. During interaction, the memory contents required for decision making change with the agent's state, goal, and task progress, while many contents remain shared across consecutive decisions. However, existing memory modules are typically accessed through separate interfaces, so each updated memory context is often processed as a new input to the foundation model. This prevents selective key-value (KV) cache reuse for unchanged memory contents and forces full KV cache recomputation even when much of the memory context remains valid. We introduce HeMeR, an inference framework that performs KV reconciliation between dynamically updated memory contexts and reusable KV states. HeMeR tracks declarative, procedural, and working memory contents across action decisions, preserves KV states for unchanged contents, and reconciles only the KV states affected by memory-content updates. This enables efficient and stable inference as memory contents evolve during interaction. We evaluate HeMeR on ALFWorld, Habitat, and real-world robotic deployments requiring coordinated use of heterogeneous memory contents. In the real-world setting, HeMeR achieves 83.20% task success and reduces per-step inference time from 2.94 to 1.87 seconds compared with MemRL, while preserving compatible KV states as task progress updates the memory context.

