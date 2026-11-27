---
type: paper
node_id: paper:zheng2026_efficient_serving_dynamic
title: "Efficient Serving for Dynamic Agent Workflows with Prediction-based KV-Cache Management"
authors: ["Haoyu Zheng", "Fangcheng Fu", "Jia Wu", "Binhang Yuan", "Yongqiang Zhang", "Hao Wang", "Yuanyuan Zhu", "Xiao Yan", "Jiawei Jiang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2605.06472"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:06:32Z
---

# Efficient Serving for Dynamic Agent Workflows with Prediction-based KV-Cache Management

## One-line thesis
_TODO: fill in after reading._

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

> LLM-based workflows compose specialized agents to execute complex tasks, and these agents usually share substantial context, allowing KV-Cache reuse to save computation. Existing approaches either manage KV-Cache at agent level and fail to exploit the reuse opportunities within workflows, or manage cache at the workflow level but assume that each workflow calls a static sequence of agents. However, practical workflows are typically dynamic, where the sequence of invoked agents and thus induced cache reuse opportunities depend on the context of each task. To serve such dynamic workflows efficiently, we build a system dubbed PBKV (\textbf{P}rediction-\textbf{B}ased \textbf{KV}-Cache Management). For each workflow, PBKV predicts the agent invocations in several future steps by fusing the guidance from historical workflows and context of the target workflow. Based on the predictions, PBKV estimates the reuse potential of cache entries and keeps the high-potential entries in GPU memory. To be robust to prediction errors, PBKV utilizes the predictions conservatively during both cache eviction and prefetching. Experiments on three workflow benchmarks show that PBKV achieves up to $1.85\times$ speedup over LRU on dynamic workflows, and up to $1.26\times$ speedup over the SOTA baseline KVFlow on the static workflow.

