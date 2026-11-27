---
type: paper
node_id: paper:colaco2026_what_keep_what
title: "What to Keep, What to Forget: A Rate--Distortion View of Memory Compaction in LLMs and Agents"
authors: ["Ashwin Gerard Colaco", "Nada Lahjouji"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2607.08032"
  doi: null
  s2: null
tags: ["cross-cutting", "c-m-k", "survey-framework"]
added: 2026-11-27T16:52:52Z
---

# What to Keep, What to Forget: A Rate--Distortion View of Memory Compaction in LLMs and Agents

## One-line thesis
Frames KV eviction, prompt pruning, architectural state and agent memory consolidation as one rate-distortion retain-vs-discard problem; notes repeated agent compaction is rarely measured and no benchmark spans all layers.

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

> Large language models, and the agents built on them, spend an ever-growing share of their compute and memory on remembering: caching attention keys and values, carrying long prompts, maintaining recurrent state, and storing what happened in previous turns and sessions. Because none of this memory is free, four largely separate research communities have each learned to compact it. They evict or quantize the KV cache, prune or distill prompts, bound architectural state, and consolidate agent memory. We argue that these are instances of one problem: a rate--distortion decision about what context-derived information to retain versus discard, at what fidelity, under a resource budget, so as to preserve downstream task utility. We make this lens precise with a single compaction objective and a layer-agnostic lower bound, use it to build a seven-axis taxonomy that classifies methods from across the stack uniformly, and use it to transfer mechanisms between layers that have never been connected, from serving-stack KV management to agent long-term memory. Two patterns hold across the survey. At every layer the signal that decides what to keep is attention magnitude or recency, and it fails in the same way everywhere, by discarding, before the query is known and with no way to undo it, information the query later needs. And while compression is measured carefully on single-turn long context, the repeated compaction that agents actually perform is almost never measured, and no benchmark holds one budget axis across all the layers at once. We turn both observations into a benchmark proposal, a small reference experiment, and a set of compaction-aware design principles, and we map the open problems.

