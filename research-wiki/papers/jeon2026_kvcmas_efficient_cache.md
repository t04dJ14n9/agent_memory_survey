---
type: paper
node_id: paper:jeon2026_kvcmas_efficient_cache
title: "KVCMAS: Efficient KV cache Correction for Shared Context in Multi-Agent Systems"
authors: ["Hyesung Jeon", "Hyeongju Ha", "Seoyoung Lee", "Beomseok Kang", "Jae-Joon Kim"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2609.34060"
  doi: null
  s2: null
tags: ["m3-kv", "multi-agent", "non-prefix-reuse"]
added: 2026-11-27T16:47:55Z
---

# KVCMAS: Efficient KV cache Correction for Shared Context in Multi-Agent Systems

## One-line thesis
KVCMAS corrects shared-context KV across prompt-specialized agents with compact low-rank deviations chained along the workflow, 2.0x TTFT vs no sharing.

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

> Prompt-specialized multi-agent systems enable multiple agents to share a model while performing complementary roles to solve complex tasks. However, agent-specific prefixes change the KV cache generated for the same shared context, causing each agent to repeatedly prefill the growing context and construct a separate cache with high computation and memory overhead. Selective recomputation reduces this redundancy but still retains substantial model execution, while existing delta correction methods either support only recurring context relations or maintain memory-intensive online correction states for dynamically changing context. For first seen shared context, these methods also construct a reference cache outside the agent workflow, and an approximate correction at the first agent affects the outputs passed to subsequent agents. We present KVCMAS, an online KV cache correction framework that represents cross-agent cache deviations using compact low-rank states and seamlessly chains corrections along the agent workflow without an additional reference prefill. This design supports dynamically changing shared context while preserving an exact first-agent cache. Across multiple language and vision-language workloads, KVCMAS matches or improves the accuracy of prior KV cache sharing methods while achieving the lowest TTFT under highly concurrent serving. Under controlled serving traces, it provides a 2.0x TTFT speedup over inference without KV cache sharing and reduces peak GPU memory by up to 3.7x relative to a prior KV cache correction method. These results establish KVCMAS as an accurate and scalable KV cache sharing approach for prompt-specialized multi-agent serving.

