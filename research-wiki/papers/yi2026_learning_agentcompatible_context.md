---
type: paper
node_id: paper:yi2026_learning_agentcompatible_context
title: "Learning Agent-Compatible Context Management for Long-Horizon Tasks"
authors: ["Lu Yi", "Runlin Lei", "Liuyi Yao", "Yuexiang Xie", "Yuyang Li", "Wenhao Zhang", "Zhewei Wei", "Yaliang Li", "Jian-Yun Nie"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2605.30785"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:06:32Z
---

# Learning Agent-Compatible Context Management for Long-Horizon Tasks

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

> LLM agents increasingly face long-horizon tasks such as web search and deep research in real-world applications, where accumulated context can cause long-context degradation and reasoning failures. Prior work mitigates this through context management with agent-side context control or fixed strategies such as summarization, which require training the agent itself for adaptation - making it impractical for closed-source agents and ignoring that different agents may require different strategies. We introduce Adaptive Context Management (AdaCoM), which trains an external LLM to manage the context of a frozen agent through flexible modification actions and end-to-end reinforcement learning. Across diverse agents on web search and deep research benchmarks, AdaCoM substantially improves performance by preserving task constraints and progress while pruning stale content. The learned strategies reveal a Fidelity-Reliability Trade-off: agents with higher vanilla ReAct performance benefit from higher-fidelity context preservation, whereas lower-performing agents require more aggressive compression to stay within a reliable reasoning regime. Transfer experiments show that AdaCoM generalizes most effectively across agents with similar capability (measured by vanilla ReAct performance), suggesting a practical path toward reusable context managers for agent systems.

