---
type: paper
node_id: paper:ma2026_mortis_compilerguided_kvcache
title: "MORTIS: Compiler-Guided KV-Cache Management for LLM Agent Programs"
authors: ["Xiaoyu Ma", "Jayanaka L. Dantanarayana", "Savini Kashmira", "Baichuan Li", "Lingjia Tang", "Jason Mars"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2611.08638"
  doi: null
  s2: null
tags: ["cross-cutting", "c-k", "compiler"]
added: 2026-11-27T16:52:38Z
---

# MORTIS: Compiler-Guided KV-Cache Management for LLM Agent Programs

## One-line thesis
MORTIS uses compiler analysis of typed prompt components to reorder them for prefix reuse and to drive KV retention, eviction and prefetch for agent programs (1.99x JCT vs SGLang).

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

> Existing agent serving systems divide each prompt into a reusable prefix and an opaque suffix, managing the KV-cache at this coarse granularity without distinguishing the components within each part. We observe that prompt components differ in which LLM calls share their values and how long those values remain reusable, a property we term intra-prompt heterogeneity. Our key insight is that, in frameworks that generate prompts from typed LLM function calls, these components correspond to program variables, allowing compiler analysis to recover their sharing patterns and lifetimes. We present MORTIS, a compiler-serving co-design that combines this analysis with runtime observations to improve KV-cache management. MORTIS reorders prompt components to expose additional prefix reuse and uses their predicted reuse and lifetimes to guide cache retention, eviction, and prefetching. Our evaluation shows that MORTIS achieves up to 1.99x job completion time (JCT) speedup and 1.97x throughput improvement over SGLang, with geometric-mean speedups of 1.45x and 1.49x, respectively.

