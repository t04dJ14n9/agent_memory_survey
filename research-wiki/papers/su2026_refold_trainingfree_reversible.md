---
type: paper
node_id: paper:su2026_refold_trainingfree_reversible
title: "ReFold: Training-Free Reversible Inter-Turn Context Folding for Long-Horizon Agents"
authors: ["Yupeng Su", "Jiayi Tian", "Zheng Zhang", "Souvik Kundu"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2610.07863"
  doi: null
  s2: null
tags: ["m1-context", "folding", "prefix-cache-aware"]
added: 2026-11-27T16:26:46Z
---

# ReFold: Training-Free Reversible Inter-Turn Context Folding for Long-Horizon Agents

## One-line thesis
ReFold is a training-free reversible rendering layer that stubs re-shown content and folds finished turns, re-rendering the cached prefix only every few steps; it halves per-session KV memory without hurting success.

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

> Long-horizon LLM agents act on an append-only interaction history that is re-sent to the model at every step, so the context and its cost grow with steps until the sessions exceed the context window. Existing methods manage the context through context requirement prediction, relying on additional model calls, heuristic rules, or trained policies. However, these predictive approaches introduce runtime overhead, invalidate prefix caches, and permanently discard content with no guarantee of recovery. To overcome these limitations, we introduce ReFold: a training-free rendering layer that preserves the underlying interaction history while compressing only the model's rendered context. It removes two kinds of inter-turn redundancy without an auxiliary predictor: content an earlier turn already displayed, replaced by a stub, and turns the agent itself reports finished, folded into a one-line note. Both operators use chunked rendering, rewriting the cached prefix once every few steps rather than at every step. Every removal is strictly reversible, a wrong removal costs one restore from the history rather than permanent content loss. Because it operates at the rendering layer, ReFold is plug-and-play across standard ReAct-style harnesses. Evaluations across five long-horizon benchmarks and two frontier LLMs demonstrate that ReFold reduces token consumption by up to 2.5x and halves the KV-cache memory per session without degrading task success rates. Under capped context budgets, it avoids up to 92% of forced compactions. Under concurrent serving workloads, it reduces request queuing delays by up to 100%, accelerating inference by up to 1.7x, while cutting inference costs by up to 3.4x.

