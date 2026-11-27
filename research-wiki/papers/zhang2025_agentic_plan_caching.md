---
type: paper
node_id: paper:zhang2025_agentic_plan_caching
title: "Agentic Plan Caching: Test-Time Memory for Fast and Cost-Efficient LLM Agents"
authors: ["Qizheng Zhang", "Michael Wornow", "Gerry Wan", "Kunle Olukotun"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2506.14852"
  doi: null
  s2: null
tags: ["m3-kv", "m2-memory", "semantic-cache", "plan"]
added: 2026-11-27T16:47:37Z
---

# Agentic Plan Caching: Test-Time Memory for Fast and Cost-Efficient LLM Agents

## One-line thesis
Agentic Plan Caching stores and adapts plan templates from finished agent runs as test-time memory, cutting cost 50.31% and latency 27.28% on average.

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

> LLM-based agent applications have shown increasingly remarkable capabilities in complex workflows but incur substantial costs and latency due to extensive planning and reasoning requirements. Existing LLM caching techniques (like context caching and semantic caching), primarily designed for serving chatbots, are insufficient for agent applications where outputs depend on external data and environmental contexts. We propose Agentic Plan Caching (APC), a novel test-time memory that extracts, stores, adapts, and reuses structured plan templates from planning stages of agent applications across semantically similar tasks to reduce the cost and latency of serving. Unlike traditional semantic caching, our system extracts plan templates from completed agent executions at test-time, employs keyword extraction to match new requests against cached plans, and utilizes lightweight models to adapt these templates to task-specific plans with contexts. Evaluation across multiple real-world agent applications shows that our system can reduce costs by 50.31% and latency by 27.28% on average while maintaining performance, offering a more efficient solution for serving LLM-based agents that complements existing LLM serving infrastructures.

