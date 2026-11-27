---
type: paper
node_id: paper:sun2025_scaling_longhorizon_llm
title: "Scaling Long-Horizon LLM Agent via Context-Folding"
authors: ["Weiwei Sun", "Miao Lu", "Zhan Ling", "Kang Liu", "Xuesong Yao", "Yiming Yang", "Jiecao Chen"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2510.11967"
  doi: null
  s2: null
tags: ["m1-context", "folding", "kv-rollback", "rl"]
added: 2026-11-27T16:26:24Z
---

# Scaling Long-Horizon LLM Agent via Context-Folding

## One-line thesis
Context-Folding gives agents branch/return actions that fold a sub-trajectory into a summary and roll the KV cache back to the branch point; FoldGRPO trains it, matching ReAct with a 10x smaller active context.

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

> Large language model (LLM) agents are fundamentally constrained by context length on long-horizon tasks. We introduce Context-Folding, a framework that empowers agents to actively manage their working context. An agent can procedurally branch into a sub-trajectory to handle a subtask and then fold it upon completion, collapsing the intermediate steps while retaining a concise summary of the outcome. To make this behavior learnable, we develop an end-to-end reinforcement learning framework FoldGRPO with specific process rewards to encourage effective task decomposition and context management. On complex long-horizon tasks (Deep Research and SWE), our folding agent matches or outperforms the ReAct baselines while using an active context 10$\times$ smaller and significantly outperforms models that rely on summarization-based context management.

