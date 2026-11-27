---
type: paper
node_id: paper:pandey2026_agentkvshift_efficient_cache
title: "AgentKVShift: Efficient KV Cache Reuse for Agentic Memory Systems"
authors: ["Nilesh Prasad Pandey", "Jason Kong", "Lanxiang Hu", "Quanling Zhao", "Yujie Zhao", "Onat Gungor", "Hao Zhang", "Tajana Rosing"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2607.21604"
  doi: null
  s2: null
tags: ["m3-kv", "m2-memory", "named-system", "non-prefix-reuse", "cross-cutting"]
added: 2026-11-27T16:45:18Z
---

# AgentKVShift: Efficient KV Cache Reuse for Agentic Memory Systems

## One-line thesis
AgentKVShift reuses KV of retrieved agentic-memory units with a probe-estimated memory-level residual correction applied to all reused tokens, reaching near full-recompute quality at 10-30% refresh.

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

> Memory-augmented LLM agents maintain context across hundreds of interactions through agentic memory systems that actively curate retrieved content with LLM-generated metadata such as summaries, keywords, and tags. From an inference cost standpoint, every retrieval triggers a full re-encoding of these structured memory units into Key-Value (KV) states, which dominates prefill latency. Existing training-free KV reuse methods mitigate this by selectively recomputing a small fraction of tokens, but were designed for RAG-style raw passages and degrade on structured agentic memories. We present AgentKVShift, a training-free, probe-guided KV residual correction method that operates per retrieved memory unit. One of the crucial insights we demonstrate is that the per-memory KV reuse residual decomposes into a shared memory-level offset plus small token-wise fluctuations. Estimating this offset from a small probe set allows us to correct every reused token by a single weighted correction. Unlike prior reuse methods which decide which tokens to recompute and leave the rest of the cache stale, AgentKVShift also corrects the tokens it does not recompute, turning the refresh budget into useful signal across the entire chunk. Across four open-source LLMs spanning 3B to 32B parameters and two long-horizon agentic memory benchmarks (long-term dialogue and agentic applications), AgentKVShift achieves near full recompute performance while refreshing only 10-30% of the cache, outperforming baselines at the same recompute ratio. It requires up to 5x lower recompute to reach this near-full performance, which prior reuse methods only attain at 45-55% refresh. In this regime, AgentKVShift delivers prefill speedups of 2-3.5x over no-KV-reuse on a single A100. AgentKVShift orthogonally composes with KV cache quantization, retaining over 2x the F1 of prior reuse methods under aggressive 2- and 4-bit settings.

