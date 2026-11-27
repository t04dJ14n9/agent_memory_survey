---
type: paper
node_id: paper:zhang2026_learning_agent_execution
title: "Learning Agent Execution for KV-Cache Management in Agentic Serving"
authors: ["Rui Zhang", "Chaeeun Kim", "Shaoting Feng", "Kuntai Du", "Yuhan Liu", "Yi Zhong", "Cheng-Wei Ching", "Junchen Jiang", "Liting Hu"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2608.14624"
  doi: null
  s2: null
tags: ["m3-kv", "multi-agent", "learned-eviction"]
added: 2026-11-27T16:45:40Z
---

# Learning Agent Execution for KV-Cache Management in Agentic Serving

## One-line thesis
CacheScout learns agent execution transitions online to drive KV eviction and prefetch in multi-agent serving on vLLM, raising hit rate 10-18 points.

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

> Multi-agent LLM systems have emerged as an important deployment paradigm for AI services, where each user request is decomposed into a sequence of specialized agents. Across these workflows, every agent repeatedly executes a fixed context consisting of system prompts, tool definitions, and few-shot examples, creating substantial opportunities for KV-cache reuse. Existing LLM serving systems, however, manage KV-cache reactively using prefix caching and recency-based replacement, causing reusable agent contexts to be evicted before their next invocation and forcing repeated recomputation. We present CacheScout, an agent-aware KV-cache runtime layer for multi-agent LLM serving. The key insight is that future KV-cache reuse is governed by agent execution semantics rather than cache recency alone. CacheScout captures these semantics by learning agent execution transitions online, without requiring predefined workflow graphs or offline training, and uses the learned execution model to guide both cache eviction and proactive prefetching while leaving the serving critical path unchanged. We implement CacheScout on top of vLLM. Across representative real-world multi-agent workloads, CacheScout improves KV-cache hit rate by 10-18 percentage points, reduces mean TTFT by 18-45%, lowers mean per-turn latency by 29-38%, and increases peak throughput by up to 57%. These benefits also generalize to larger models, reducing TTFT by up to 54% while sustaining 37% higher throughput.

