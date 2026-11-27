---
type: paper
node_id: paper:bian2025_tokencake_kvcachecentric_serving
title: "TokenCake: A KV-Cache-centric Serving Framework for LLM-based Multi-Agent Applications"
authors: ["Zhuohang Bian", "Feiyang Wu", "Zhuoran Li", "Teng Ma", "Youwei Zhuo"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2510.18586"
  doi: null
  s2: null
tags: ["m3-kv", "multi-agent", "offload", "tool-call"]
added: 2026-11-27T16:45:33Z
---

# TokenCake: A KV-Cache-centric Serving Framework for LLM-based Multi-Agent Applications

## One-line thesis
TokenCake offloads idle agents' KV during function calls with predictive upload and partitions GPU KV memory by agent-graph and runtime priority, cutting latency up to 47% vs vLLM.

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

> Large Language Models (LLMs) are increasingly deployed in complex multi-agent applications that rely on external function calls. This workload creates severe performance challenges for the KV Cache: spatial contention leads to the eviction of critical agents' caches and temporal underutilization leaves the cache of agents stalled on long-running function calls idling in GPU memory. We present TokenCake, a KV-Cache-centric serving framework that bridges this gap by co-optimizing scheduling and memory management through an agent-aware design. TokenCake's Temporal Scheduler employs an event-driven, opportunistic policy to proactively offload idle KV Caches during function calls and uses predictive uploading to hide data transfer latency. TokenCake's Spatial Scheduler uses dynamic memory partitioning, guided by a hybrid priority metric combining graph structure and runtime state, to reserve GPU memory for critical-path agents. Our evaluation on representative multi-agent benchmarks shows that TokenCake reduces end-to-end latency by up to 47.06% in memory-constrained settings and improves effective GPU utilization by 16.9 percentage points compared to vLLM. TokenCake is publicly available at https://github.com/pkulemonade/TokenCake.

