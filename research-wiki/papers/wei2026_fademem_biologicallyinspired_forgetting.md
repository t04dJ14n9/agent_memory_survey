---
type: paper
node_id: paper:wei2026_fademem_biologicallyinspired_forgetting
title: "FadeMem: Biologically-Inspired Forgetting for Efficient Agent Memory"
authors: ["Lei Wei", "Xiao Peng", "Xu Dong", "Niantao Xie", "Bin Wang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2601.18642"
  doi: null
  s2: null
tags: ["m2-memory", "forgetting", "decay"]
added: 2026-11-27T16:37:49Z
---

# FadeMem: Biologically-Inspired Forgetting for Efficient Agent Memory

## One-line thesis
FadeMem applies adaptive exponential decay over a dual-layer memory with LLM-guided conflict resolution and fusion, cutting storage 45% on MSC, LoCoMo and LTI-Bench.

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

> Large language models deployed as autonomous agents face critical memory limitations, lacking selective forgetting mechanisms that lead to either catastrophic forgetting at context boundaries or information overload within them. While human memory naturally balances retention and forgetting through adaptive decay processes, current AI systems employ binary retention strategies that preserve everything or lose it entirely. We propose FadeMem, a biologically-inspired agent memory architecture that incorporates active forgetting mechanisms mirroring human cognitive efficiency. FadeMem implements differential decay rates across a dual-layer memory hierarchy, where retention is governed by adaptive exponential decay functions modulated by semantic relevance, access frequency, and temporal patterns. Through LLM-guided conflict resolution and intelligent memory fusion, our system consolidates related information while allowing irrelevant details to fade. Experiments on Multi-Session Chat, LoCoMo, and LTI-Bench demonstrate superior multi-hop reasoning and retrieval with 45\% storage reduction, validating the effectiveness of biologically-inspired forgetting in agent memory systems.

