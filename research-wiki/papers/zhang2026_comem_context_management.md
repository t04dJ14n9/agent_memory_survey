---
type: paper
node_id: paper:zhang2026_comem_context_management
title: "CoMem: Context Management with A Decoupled Long-Context Model"
authors: ["Yuwei Zhang", "Chengyu Dong", "Shuowei Jin", "Changlong Yu", "Hejie Cui", "Hongye Jin", "Xinyang Zhang", "Hamed Bonab", "Colin Lockard", "Jianshu Chen", "Zhenyu Shi", "Jingbo Shang", "Xian Li", "Bing Yin"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2605.30842"
  doi: null
  s2: null
tags: ["cross-cutting", "c-m", "async-summarization"]
added: 2026-11-27T16:53:11Z
---

# CoMem: Context Management with A Decoupled Long-Context Model

## One-line thesis
CoMem decouples a long-context memory model that summarizes asynchronously (k-step-off) from the agent, cutting SWE-Bench-Verified latency 1.4x.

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

> Context management enables agentic models to solve long-horizon tasks through iterative summarization of previous interaction histories. However, this process typically incurs substantial decoding overhead for the extra summarization tokens, which significantly affect the end-to-end response latency at deployment. In this paper, we introduce CoMem, a novel framework that decouples memory management from the primary agent workflow, enabling these processes to execute in parallel. We propose a $k$-step-off asynchronous pipeline that overlaps the memory model's summarization with the agent's inference, effectively masking the latency of context processing. To ensure robustness under this asynchronous setting, we introduce a reward-driven training strategy that aligns the memory model to capture sufficient statistics for the agent's decision-making. Theoretical analysis confirms that CoMem offers a superior efficiency-effectiveness trade-off compared to coupled architectures. Our extensive experimental results on SWE-Bench-Verified show that CoMem provides 1.4x latency improvements upon vanilla long-context solutions while preserving most of the performance. Furthermore, we demonstrate that these latency gains scale favorably with increased system throughput, offering a modular path forward for the independent optimization of agent reasoning and memory compression.

