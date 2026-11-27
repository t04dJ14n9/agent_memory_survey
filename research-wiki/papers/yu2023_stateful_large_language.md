---
type: paper
node_id: paper:yu2023_stateful_large_language
title: "Stateful Large Language Model Serving with Pensieve"
authors: ["Lingfan Yu", "Jinkun Lin", "Jinyang Li"]
year: 2023
venue: "arXiv"
external_ids:
  arxiv: "2312.05516"
  doi: null
  s2: null
tags: ["m3-kv", "multi-turn", "contrast"]
added: 2026-11-27T16:46:09Z
---

# Stateful Large Language Model Serving with Pensieve

## One-line thesis
Pensieve keeps conversation KV across turns in GPU/CPU tiers with multi-token attention over non-contiguous cache, 1.14-3.0x throughput vs vLLM (chat contrast).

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

> Large Language Models (LLMs) are wildly popular today and it is important to serve them efficiently. Existing LLM serving systems are stateless across requests. Consequently, when LLMs are used in the common setting of multi-turn conversations, a growing log of the conversation history must be processed alongside any request by the serving system at each turn, resulting in repeated processing. In this paper, we design $Pensieve$, a system optimized for multi-turn conversation LLM serving. $Pensieve$ maintains the conversation state across requests by caching previously processed history to avoid duplicate processing. $Pensieve$'s multi-tier caching strategy can utilize both GPU and CPU memory to efficiently store and retrieve cached data. $Pensieve$ also generalizes the recent PagedAttention kernel to support attention between multiple input tokens with a GPU cache spread over non-contiguous memory. Our evaluation shows that $Pensieve$ can achieve $1.14$-$3.0\times$ the throughput of vLLM and TensorRT-LLM and significantly reduce latency.

