---
type: paper
node_id: paper:fu2026_capture_lifecycle_cache
title: "Capture the lifecycle: KV Cache management in ReAct Agents with KVTether"
authors: ["Kaihua Fu", "Yukun Zhou", "Chaokun Chang", "Yinghao Yu", "Luping Wang", "Guodong Yang", "Jiuchen Shi", "Quan Chen", "Wei Wang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2609.39819"
  doi: null
  s2: null
tags: ["m3-kv", "named-system", "lifecycle", "harness-semantics"]
added: 2026-11-27T16:45:14Z
---

# Capture the lifecycle: KV Cache management in ReAct Agents with KVTether

## One-line thesis
KVTether traces harness semantic primitives to give each message's KV a lifecycle state (live, dead, live-but-idle), reclaiming dead KV first and protecting idle KV awaiting reuse; latency -26.3% vs LMCache, -17.4% vs MORI.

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

> Efficient serving of long-context reasoning-and-acting (ReAct) agents relies on KV cache reuse to reduce large language model (LLM) prefill latency and monetary cost. However, a semantic gap exists between agent harnesses and the underlying serving stack. Through context mutation, tool execution, and subagent coordination, context messages may become actively engaged, permanently discarded, and temporarily unused, while the serving stack only observes accesses to the corresponding KV cache. This lifecycle blindness prevents recency-only policies such as LRU from reclaiming dead KV promptly and from preserving older KV that will be reused sooner than newer entries. We present KVTether, a lifecycle-aware KV cache management framework for ReAct agents. By tracing semantic primitives embedded in agent harnesses, KVTether captures runtime lifecycle semantics during highly dynamic execution. KVTether then translates message-level semantics into KV-level lifecycle states and uses these states to drive state-prioritized cache management without exposing physical complexities to agent harnesses. After reclaiming dead KV, KVTether preferentially preserves live-but-idle KV that is waiting for reuse, reducing premature eviction before reuse. Across agent benchmarks and production workloads, KVTether reduces end-to-end request latency by up to 26.3% and 17.4% relative to LMCache and MORI, respectively, and lowers estimated task cost by 40.0% and 33.2% on average.

