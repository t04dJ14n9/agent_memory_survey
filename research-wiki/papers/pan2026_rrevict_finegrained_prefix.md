---
type: paper
node_id: paper:pan2026_rrevict_finegrained_prefix
title: "RR-Evict: Fine-Grained Prefix Cache Eviction beyond LRU for Agentic LLM Serving"
authors: ["Zaifeng Pan", "Chris Wu", "Zhengding Hu", "Xinwei Qiang", "Zhongkai Yu", "Yufei Ding"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2609.32278"
  doi: null
  s2: null
tags: ["m3-kv", "eviction", "fairness"]
added: 2026-11-27T16:47:26Z
---

# RR-Evict: Fine-Grained Prefix Cache Eviction beyond LRU for Agentic LLM Serving

## One-line thesis
RR-Evict spreads prefix-cache reclamation round-robin over idle agents' trajectory tails instead of LRU, cutting P99 TTFT up to 75.4% on SGLang.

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

> LLM-based agents execute long-horizon tasks through repeated model calls interleaved with tool execution and user interaction. As each call extends the history accumulated in previous turns, prefix caching avoids repeated prefill of the agent's entire context. However, the aggregate cache footprint grows with context length and concurrency, forcing serving systems to reclaim cached KV tensors. We identify recency synchronization: accesses to an agent's cached history refresh its cache nodes together, causing least recently used (LRU) eviction to concentrate on a few agents' private histories. When a fully evicted agent returns, it must recompute nearly its entire accumulated context, producing a large time-to-first-token (TTFT) outlier even if most other requests retain substantial cache reuse. We present RR-EVICT, a fine-grained prefix-cache eviction strategy that distributes reclamation across idle agent trajectories. RR-EVICT visits agents in round-robin order and evicts a tail chunk from each, preserving reusable prefixes for more agents when capacity remains for idle state. Returning agents can reuse these partial histories and recompute smaller missing suffixes. The policy requires no prediction of future arrivals or tool latency. We implement RR-EVICT in SGLang and evaluate conversational and coding-agent workloads under colocated and prefill-decode-disaggregated serving. Compared with LRU, RR-EVICT reduces P99 TTFT by up to 75.4% and P99 uncached prompt tokens by up to 65.7%.

