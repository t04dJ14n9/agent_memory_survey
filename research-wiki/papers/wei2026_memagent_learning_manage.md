---
type: paper
node_id: paper:wei2026_memagent_learning_manage
title: "MemAgent: Learning to Manage Heterogeneous Memory Providers for LLM Agents"
authors: ["Yongxian Wei", "Yilin Zhao", "Runxi Cheng", "Xinrui Chen", "Chun Yuan", "Yaoru Wang", "Jiahong Yan", "Dian Li"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2609.32521"
  doi: null
  s2: null
tags: ["m2-memory", "routing", "multi-provider"]
added: 2026-11-27T16:38:03Z
---

# MemAgent: Learning to Manage Heterogeneous Memory Providers for LLM Agents

## One-line thesis
MemAgent routes among heterogeneous memory providers (trajectories, reflections, skills, knowledge) per task phase, +10.0% average accuracy on GAIA, WebWalkerQA and xBench-DS.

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

> Current agents remain largely stateless across tasks, limiting their ability to continually improve from prior interactions and making memory essential for long-horizon agentic behavior. Existing memory methods seek to reuse past experience, but most rely on a single memory representation (e.g., trajectories, reflections, skills, structured knowledge) whose effectiveness varies across task distributions. Rethinking this design space, we evaluate 13 memory methods and find that no single method generalizes across benchmarks, revealing the potential of managing heterogeneous memory providers. We formulate agent memory as a routing problem in which a memory agent decides which memory provider to retrieve from, whether to inject short-term memory, and which providers should store the resulting experience. Based on this perspective, we propose MemAgent, featuring a content-aware routing architecture and a training-data synthesis pipeline. The routing architecture combines content-aware probing before retrieval, short-term memory gating during execution, and selective multi-provider storage, while the training pipeline synthesizes phase-specific supervision for routing decisions. Across GAIA, WebWalkerQA, and xBench-DS, MemAgent improves average accuracy by 10.0% and outperforms every individual memory method across all three benchmarks. These gains come with less than 0.3% routing overhead and a 12% reduction in average task steps.

