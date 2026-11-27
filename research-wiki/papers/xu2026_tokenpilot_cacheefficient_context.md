---
type: paper
node_id: paper:xu2026_tokenpilot_cacheefficient_context
title: "TokenPilot: Cache-Efficient Context Management for LLM Agents"
authors: ["Buqiang Xu", "Zirui Xue", "Dianmou Chen", "Chenyang Fu", "Chiyu Wu", "Caiying Huang", "Chen Jiang", "Jizhan Fang", "Xinle Deng", "Yijun Chen", "Yunzhi Yao", "Xuehai Wang", "Jin Shang", "Gong Yu", "Ningyu Zhang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2606.17016"
  doi: null
  s2: null
tags: ["cross-cutting", "c-k", "prompt-cache"]
added: 2026-11-27T16:52:31Z
---

# TokenPilot: Cache-Efficient Context Management for LLM Agents

## One-line thesis
TokenPilot reconciles context pruning with prompt-cache continuity via ingestion-aware compaction and lifecycle-aware batched eviction, cutting agent cost 56-87%.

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

> As LLM agents are deployed in long-horizon sessions, context accumulation drives up inference costs. Existing approaches utilize text pruning or dynamic memory eviction to minimize token footprints; however, their unconstrained sequence mutations alter layouts, introducing prefix mismatches and cache invalidation. This reveals a critical trade-off between text sparsity and prompt cache continuity. To address this, we present TokenPilot, a dual-granularity context management framework. Globally, Ingestion-Aware Compaction acts as a framework harness to stabilize prompt prefixes and eliminate open-world environmental noise at the ingestion gate. Locally, Lifecycle-Aware Eviction monitors the ongoing residual utility of context segments, enforcing a conservative batch-turn schedule to offload content segments only when task relevance expires. Experiments on PinchBench and Claw-Eval under both isolated and continuous modes demonstrate that TokenPilot reduces costs by 61% and 56% in isolated mode, and 61% and 87% in continuous mode, while maintaining competitive performance compared to prior systems. TokenPilot has been integrated into LightRSI at https://github.com/zjunlp/RSI.

