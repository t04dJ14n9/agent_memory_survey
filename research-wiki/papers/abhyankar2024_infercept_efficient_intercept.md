---
type: paper
node_id: paper:abhyankar2024_infercept_efficient_intercept
title: "InferCept: Efficient Intercept Support for Augmented Large Language Model Inference"
authors: ["Reyna Abhyankar", "Zijian He", "Vikranth Srivatsa", "Hao Zhang", "Yiying Zhang"]
year: 2024
venue: "arXiv"
external_ids:
  arxiv: "2402.01869"
  doi: null
  s2: null
tags: ["m3-kv", "tool-call", "retention", "2024"]
added: 2026-11-27T16:45:29Z
---

# InferCept: Efficient Intercept Support for Augmented Large Language Model Inference

## One-line thesis
InferCept keeps context state across tool/environment interceptions instead of discarding and recomputing it (recompute was 37-40% of forwarding time), raising serving throughput 1.6-2x.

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

> Large language models are increasingly integrated with external environments, tools, and agents like ChatGPT plugins to extend their capability beyond language-centric tasks. However, today's LLM inference systems are designed for standalone LLMs. They treat each external interaction as the end of LLM generation and form a new request when the interaction finishes, causing unnecessary recomputation of already computed contexts, which accounts for 37-40% of total model forwarding time. This paper presents InferCept, the first LLM inference framework targeting augmented LLMs and supporting the efficient interception of LLM generation. InferCept minimizes the GPU resource waste caused by LLM interceptions and dedicates saved memory for serving more requests. InferCept improves the overall serving throughput by 1.6x-2x and completes 2x more requests per second compared to the state-of-the-art LLM inference systems.

