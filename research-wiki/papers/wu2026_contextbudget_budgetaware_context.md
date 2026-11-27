---
type: paper
node_id: paper:wu2026_contextbudget_budgetaware_context
title: "ContextBudget: Budget-Aware Context Management for Long-Horizon Search Agents"
authors: ["Yong Wu", "YanZhao Zheng", "TianZe Xu", "ZhenTao Zhang", "YuanQiang Yu", "JiHuai Zhu", "Chao Ma", "BinBin Lin", "BaoHua Dong", "HangCheng Zhu", "RuoHui Huang", "Gang Yu"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2604.01664"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:06:32Z
---

# ContextBudget: Budget-Aware Context Management for Long-Horizon Search Agents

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

> LLM-based agents show strong potential for long-horizon reasoning, yet their context size is limited by deployment factors (e.g., memory, latency, and cost), yielding a constrained context budget. As interaction histories grow, this induces a trade-off between retaining past information and staying within the context limit. To address this challenge, we propose Budget-Aware Context Management (BACM), which formulates context management as a sequential decision problem with a context budget constraint. It enables agents to assess the available budget before incorporating new observations and decide when and how much of the interaction history to compress. We further develop BACM-RL, an end-to-end curriculum-based reinforcement learning approach that learns compression strategies under varying context budgets. Experiments on compositional multi-objective QA and long-horizon web browsing benchmarks show that BACM-RL consistently outperforms prior methods across model scales and task complexities, achieving over $1.6\times$ gains over strong baselines in high-complexity settings, while maintaining strong advantages as budgets shrink, where most methods exhibit a downward performance trend.

