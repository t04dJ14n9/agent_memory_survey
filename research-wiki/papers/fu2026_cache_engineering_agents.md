---
type: paper
node_id: paper:fu2026_cache_engineering_agents
title: "Cache Engineering for Agents"
authors: ["Tianyu Fu", "Ruoxi Wang", "Zihan Min", "Zhongqi Ren", "Zhihao Li", "Tengxuan Liu", "Shengxu Mu", "Hanling Zhang", "Yu Wang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2610.28577"
  doi: null
  s2: null
tags: ["m3-kv", "m1-context", "named-system", "cache-operations", "cross-cutting"]
added: 2026-11-27T16:45:22Z
---

# Cache Engineering for Agents

## One-line thesis
Cache Engineering lets agents drop KV spans from attention and re-position retained keys instead of rewriting the trajectory, served by the AKV engine that tracks history-dependent cache states (-27.7% cost vs threshold summarization).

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

> Large Language Model (LLM) agents can handle increasingly complex tasks, navigating long trajectories of observations and actions. As these trajectories grow, key-value (KV) cache I/O and storage become the dominant cost. Trajectories can also exceed the LLM's maximum context length, requiring control over active cache growth. Prior work uses context engineering to reduce cache size by trimming or summarizing history. However, modifying the trajectory prefix invalidates subsequent cached states and triggers costly re-prefilling of retained context. Task accuracy can also suffer when too little context is retained to limit re-prefill costs. We propose cache engineering as a new scheme. It allows agents to directly control their active KV cache without modifying the trajectory or re-prefilling retained context. Specifically, agents can proactively use drop to exclude selected cache from future attention and repos to adjust retained keys' position encodings. We formalize these cache operations and identify history dependence as a serving challenge: identical token sequences can yield different cache states under different cache operation sequences, making prefix matching insufficient for correct cache reuse. Thus, we co-design the AKV serving engine. It provides a stateless interface compatible with existing serving APIs, while internally managing stateful cache reuse, eviction, and restoration. Experiments show that a tool-response rolling-drop cache policy improves average benchmark scores by 1.7 points and reduces average cost by 27.7%, compared with conventional threshold-triggered summarization. With AKV, it achieves up to 1.2x the output throughput and a 1.5x speedup in P95 request latency. Recursive self-improvement of cache policies further reduces cost by 7.1% over expert design. Our code is at https://github.com/thu-nics/AKV.

