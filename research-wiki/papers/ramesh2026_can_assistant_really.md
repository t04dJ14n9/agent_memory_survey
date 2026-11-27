---
type: paper
node_id: paper:ramesh2026_can_assistant_really
title: "Can an AI Assistant Really Forget? Auditable Deletion from Addressable Memory"
authors: ["Vishwajith Ramesh"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2607.27539"
  doi: null
  s2: null
tags: ["agent-memory", "forgetting", "deletion", "seed:native_memory"]
added: 2026-11-27T16:05:15Z
---

# Can an AI Assistant Really Forget? Auditable Deletion from Addressable Memory

## One-line thesis
Auditable deletion via a support-vector gate in frozen Gemma 3 removes exchange-specific memory rows with under 2% perplexity cost, though per-record attacks can still distinguish edited memory from never-stored baselines.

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

> An assistant can stop repeating a fact without removing it from memory. To study this difference, we install a support-vector gate in frozen Gemma 3 and record which stored keys and values belong to each exchange. A deletion request excludes the exchange's rows from the long-range readout and recalculates the gate on what remains. We check this operation against an independent refit, then compare it with running the model again on the conversation without the exchange. This second comparison matters because the exchange may already have influenced surviving memory rows. At 4B, the gated model passed checks for recall and feasible deletion on the same six of eight records admitted by the base model, at a perplexity cost under 2%. Admission fell at the smaller and larger checkpoints with the same configuration. The edited memory agreed closely with the local refit on the registered probes, and the model disclosed fewer deleted answers than when simply instructed to forget. However, an attack evaluated separately for each record could still distinguish edited memory from memory that never stored the record. Excluding an exchange's own rows therefore provides a way to edit and audit conversation memory, while leaving a measurable difference from rebuilding it without that exchange. Additional paired studies found no update-speed advantage for the current FP32 proxy and retained-answer matching below half in every tested condition.

