---
type: paper
node_id: paper:liu2026_livemem_maintaining_memory
title: "LiveMem: Maintaining Memory State Continuity in Long-Running LLM Inference"
authors: ["Zhichen Liu", "Ruihan Sun", "Hengjie Yang", "Zipeng Wu", "Zhaohan Chen", "Xiaofan Zhang", "Yang Xu"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2608.02515"
  doi: null
  s2: null
tags: ["agent-memory", "intrinsic-memory", "context-turnover", "seed:native_memory"]
added: 2026-11-27T16:04:52Z
---

# LiveMem: Maintaining Memory State Continuity in Long-Running LLM Inference

## One-line thesis
LiveMem augments full-attention LLMs with a fixed-capacity persistent memory state and state-aware serving to maintain information continuity after active context tokens are evicted.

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

> Long-running assistants and agents consume interaction streams that eventually outgrow the context. Existing context retention, summarization, and retrieval preserve access to selected history, but do not provide a persistent state over the full lifecycle when working context changes. We formulate this missing inference capability as \emph{state continuity under context turnover}: carrying computation forward through a fixed-capacity memory state whose lifetime is independent of the active context. We introduce an intrinsic memory method, \textbf{LiveMem}, which augments a pretrained full-attention LLM with a memory state that preserves the historical information over the whole lifecycle while the main attention path retains a bounded KV window. Context turnover and memory state maintaining, memory-oriented post-training, and state-aware serving jointly make this memory state load bearing after its originating tokens are released. Our experiments show that LiveMem achieves leading overall performance among evaluated systems and other intrinsic memory methods. Experiments on LongMemEval show that LiveMem is able to answer the question based on the memory state, even when the supporting evidence has been removed from the current context, and evidence-distance analysis shows that useful information persists beyond the active window. LiveMem thus establishes state continuity as a distinct and complementary abstraction for continual LLM inference.

