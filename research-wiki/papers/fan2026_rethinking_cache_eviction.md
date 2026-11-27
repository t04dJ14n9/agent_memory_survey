---
type: paper
node_id: paper:fan2026_rethinking_cache_eviction
title: "Rethinking KV Cache Eviction for Agentic LLM Serving"
authors: ["Jiakun Fan", "Han Meng", "Yuxuan Xia", "Hao Mark Chen", "Dong Li", "Dimitrios S. Nikolopoulos"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2611.00391"
  doi: null
  s2: null
tags: ["m3-kv", "named-system", "eviction", "suffix-preservation"]
added: 2026-11-27T16:45:10Z
---

# Rethinking KV Cache Eviction for Agentic LLM Serving

## One-line thesis
Penelope (Rethinking KV Cache Eviction for Agentic LLM Serving) keeps the shared prefix, evicts from the head of the remaining history and keeps the cached suffix, recomputing gaps over a GPU-CPU cache; mean TTFT -60% vs SGLang on real agent traces.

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

> Key-value (KV) caches impose substantial memory pressure on large language model serving systems, requiring cache eviction when capacity is insufficient. Existing mechanisms typically evict KV from the ends of cached sequences to preserve prefix sharing across requests. However, agent workloads repeatedly reuse long histories across successive turns. Recomputing the KV cache for tokens near the end of a sequence is substantially more expensive than for earlier tokens because their attention computation involves longer histories. To address this problem, we propose preserving shared prefixes and evicting the KV cache from the beginning of the remaining history while retaining the cached suffix. We build Penelope around this strategy by co-designing the eviction policy, KV recomputation, and unified GPU-CPU cache management. Returning requests reuse the KV cache retained in GPU or CPU memory and recompute only missing segments while preserving reuse of the cached suffix. We implement Penelope in SGLang and evaluate it on three Qwen3 model sizes using real agent traces. Compared with SGLang, Penelope reduces mean time to first token by up to 60% and job completion time by up to 37% with a GPU-only cache, and by up to 76% and 60% with a two-tier GPU-CPU cache.

