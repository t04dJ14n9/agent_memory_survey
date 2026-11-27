---
type: paper
node_id: paper:xu2024_conveyor_efficient_toolaware
title: "Conveyor: Efficient Tool-aware LLM Serving with Tool Partial Execution"
authors: ["Yechen Xu", "Xinhao Kong", "Tingjun Chen", "Danyang Zhuo"]
year: 2024
venue: "arXiv"
external_ids:
  arxiv: "2406.00059"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:06:32Z
---

# Conveyor: Efficient Tool-aware LLM Serving with Tool Partial Execution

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

> The complexity of large language model (LLM) serving workloads has substantially increased due to the integration with external tool invocations, such as ChatGPT plugins. In this paper, we identify a new opportunity for efficient LLM serving for requests that trigger tools: tool partial execution alongside LLM decoding. To this end, we design Conveyor, an efficient LLM serving system optimized for handling requests involving external tools. We introduce a novel interface for tool developers to expose partial execution opportunities to the LLM serving system and a request scheduler that facilitates partial tool execution. Our results demonstrate that tool partial execution can improve request completion latency by up to 38.8%.

