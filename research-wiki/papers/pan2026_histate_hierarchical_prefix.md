---
type: paper
node_id: paper:pan2026_histate_hierarchical_prefix
title: "HiState: Hierarchical Prefix Cache Management for Hybrid LLM Serving in Agentic Workloads"
authors: ["Zaifeng Pan", "Lucas Wang", "Xinwei Qiang", "Yanbo Zhou", "Chang Chen", "Zhengding Hu", "Yue Guan", "Yufei Ding"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2610.41508"
  doi: null
  s2: null
tags: ["m3-kv", "hybrid-models", "prefix-cache"]
added: 2026-11-27T16:46:24Z
---

# HiState: Hierarchical Prefix Cache Management for Hybrid LLM Serving in Agentic Workloads

## One-line thesis
HiState keeps hybrid-model recurrent checkpoints on SSD for prefixes agents revisit and coordinates checkpoint sparsification with stale-trajectory reclamation; p99 TTFT up to 5.73x vs vLLM-Marconi.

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

> Hybrid large language models combine full-attention and recurrent linear layers to reduce inference costs. Prefix caching can further reduce redundant computation across requests, but a recurrent checkpoint cannot recover an earlier state corresponding to a shorter prefix. Existing hybrid prefix caching systems retain checkpoints at selected boundaries to support common reuse patterns in conventional conversations. However, agent workloads modify and revisit earlier contexts, exposing reusable prefixes whose checkpoints were never saved or have already been evicted. A straightforward approach is to retain more checkpoints to reduce recomputation, but their cumulative footprint can displace reusable prefixes from other sessions and cause additional cache misses. To address these problems, we present HiState, a prefix cache management system for hybrid models serving agent workloads. Our key observation is that prefix reuse accesses all matching key-value (KV) entries but only one recurrent checkpoint, regardless of how many checkpoints are retained. This asymmetry allows HiState to retain historical checkpoints on SSD while prioritizing fast memory for KV entries: each hit retrieves only one checkpoint whose size is independent of context length. Within this hierarchy, we propose adaptive interval control to balance checkpoint storage against recomputation, and unified eviction to coordinate checkpoint sparsification with reclamation of stale trajectories. We implement HiState on top of vLLM and evaluate it on two public coding-agent trace datasets and controlled microbenchmarks. On real agent traces, HiState achieves up to 5.73x and 5.44x speedups in p99 TTFT over vLLM-Marconi and SGLang-HiCache, respectively.

