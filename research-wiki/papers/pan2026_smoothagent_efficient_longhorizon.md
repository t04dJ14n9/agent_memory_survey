---
type: paper
node_id: paper:pan2026_smoothagent_efficient_longhorizon
title: "SmoothAgent: Efficient Long-Horizon LLM-Based Agent Serving with Lookahead Context Engineering"
authors: ["Zaifeng Pan", "Qianxu Wang", "Zhengding Hu", "Chang Chen", "Yue Guan", "Yanbo Zhou", "Steven Swanson", "Yufei Ding"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2607.00151"
  doi: null
  s2: null
tags: ["cross-cutting", "c-k", "serving"]
added: 2026-11-27T16:52:34Z
---

# SmoothAgent: Efficient Long-Horizon LLM-Based Agent Serving with Lookahead Context Engineering

## One-line thesis
SmoothAgent prepares KV for transformed agent context ahead of time (lookahead context engineering) so context transformations no longer force blocking re-prefill; TTFT up to 11.9x lower.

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

> LLM-based agents execute multi-turn workflows with continuously growing contexts, where LLM calls are interleaved with tool invocations and environment feedback. To maintain model quality, modern agent frameworks rely on context engineering strategies such as offloading, reduction, and isolation to control the context length. However, these strategies introduce significant context transformation overhead: each transformation invalidates existing KV caches and triggers re-prefill, leading to increased time-to-first-token (TTFT). In this paper, we identify that context transformations are segment-decomposable, where the transformation of a prefix is independent of future tokens. This property enables transformations to be executed ahead of time. Based on this insight, we propose a lookahead programming model that allows agent frameworks to express context transformations as asynchronous operations without modifying their execution logic. The runtime proactively executes these transformations and prepares transformed KV caches in advance, enabling direct context replacement without blocking. We further design a lookahead-aware scheduler in LLM serving systems to support these asynchronous requests alongside latency-critical workloads with controlled interference. We implement our approach to support representative context engineering strategies and integrate it into existing agent frameworks and LLM serving systems. Experiments show that our approach effectively eliminates transformation overhead and reduces TTFT by up to 11.9x.

