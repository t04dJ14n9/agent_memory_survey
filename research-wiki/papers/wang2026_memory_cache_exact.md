---
type: paper
node_id: paper:wang2026_memory_cache_exact
title: "Memory as a cache: Exact context reuse and deletion by construction"
authors: ["Shengyao Wang", "Jiang Liu"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2609.32395"
  doi: null
  s2: null
tags: ["kv-cache", "memory-as-cache", "deletion", "cross-cutting", "seed:native_memory"]
added: 2026-11-27T16:05:11Z
---

# Memory as a cache: Exact context reuse and deletion by construction

## One-line thesis
SMem encodes context blocks independently into memory rows read through cross-attention, so memory composes exactly at fixed block indices and deleting a block is an exact O(b) update.

## Problem / Gap
The transformer KV cache entangles every token's representation with its entire prefix, so a passage cannot be reused under a different prefix or removed without recomputing everything after it. Exact cache reuse is therefore limited to shared prefixes.

## Method
SMem is an architecture whose context representation is a cache by construction. A block-local encoder maps each block to memory rows independently of other blocks, and a reader conditions generation on their union through cross-attention. For every parameter setting, memory composes exactly at fixed block indices, deleting a block is an exact O(b) update for b-token blocks, and the memory state is independent of the edit path.

## Key Results
- At 4x the training context, SMem retrieves planted needles at distances of 31 and 63 blocks (exact match 0.14-0.28) where learned-position, RoPE and Block-Attention-style transformers all score at most 0.02; a fully cached context is served at a near-constant 3.1-6.2 ms.
- Batched decode stores 34-38% fewer KV rows and runs 1.4-1.7x faster when bandwidth-bound; deletion beats suffix recomputation by 8.5x at 512 blocks and 452x at 4096 blocks.
- Perplexity gap of -4.7% to +2.8% (negative favors SMem) against a parameter-matched transformer, at 160M-1.5B on FineWeb-Edu.

## Assumptions
- Composition is exact at fixed block indices (not arbitrary positions) and for b-token blocks.
- Comparisons use a shared recipe and a parameter-matched transformer with the same positional scheme.

## Limitations / Failure Modes
- Perplexity cost of up to +2.8% against the matched transformer; evaluated only at 160M-1.5B.
- The 4096-block deletion results (32-256x the trained length) probe the cost model rather than a served regime.
- Requires a new architecture and training; applying it to existing pretrained LLMs (not evaluated in abstract).

## Reusable Ingredients
- Block-local encoding plus cross-attention over the union of block memory rows, giving exact deletion and path-independent state.
- Exact O(b) block deletion as a primitive for memory removal.
- Composition with RoPE (closes 29-59% of SMem's gap to a RoPE transformer at 160M and 410M).

## Open Questions
- Can exact block-level composition and deletion be obtained on existing pretrained LLMs without training a new architecture?
- How does block-index-fixed composition handle agent contexts whose blocks are reordered or inserted?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Treats memory itself as an exactly reusable and deletable cache, bridging agent memory management (deletion) and KV-cache reuse beyond shared prefixes. It is a candidate ingredient for a framework that jointly governs context, memory and cache.

## Abstract (original)

> The KV cache of a transformer entangles every token's representation with its entire prefix: a passage encoded once cannot be reused under a different prefix or removed without recomputing everything after it, so exact cache reuse is limited to shared prefixes. We present SMem, an architecture whose context representation is a cache by construction. A block-local encoder maps each block to memory rows independently of other blocks, and a reader conditions generation on their union through cross-attention. For every parameter setting, memory composes exactly at fixed block indices, deleting a block is an exact $O(b)$ update for $b$-token blocks, and the memory state is independent of the edit path. At $4\times$ the training context, under the shared recipe, SMem retrieves planted needles beyond any trained-length window (exact match 0.14-0.28 at distances of 31 and 63 blocks), where learned-position, RoPE, and Block-Attention-style transformers all score at most 0.02. A fully cached context is served by computing one block alone at a near-constant 3.1-6.2 ms, whereas cold prefill grows with context; batched decode stores 34-38% fewer KV rows and runs 1.4-1.7$\times$ faster when bandwidth-bound; and deletion beats suffix recomputation by 8.5$\times$ at 512 blocks and 452$\times$ at 4096 blocks (32-256$\times$ the trained length, probing the cost model rather than a served regime). The cost is a perplexity gap of -4.7% to +2.8% (negative favors SMem) against a parameter-matched transformer with the same positional scheme, at 160M-1.5B on FineWeb-Edu across two recipes and a learning-rate search. SMem also composes with RoPE: at 160M and 410M the composite matches or leads the matched transformer and closes 29-59% of SMem's gap to a RoPE transformer. Dropping prefix entanglement thus keeps perplexity comparable while making the cache exactly composable and editable.

