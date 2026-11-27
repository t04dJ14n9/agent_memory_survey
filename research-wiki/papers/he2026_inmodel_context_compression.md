---
type: paper
node_id: paper:he2026_inmodel_context_compression
title: "In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents"
authors: ["Xuning He", "Kai Fan", "Runyu Zhang", "Binghuan Wang", "Yuxiang Zhang", "Xue Jiang", "Yihong Dong"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2610.41291"
  doi: null
  s2: null
tags: ["m1-context", "m3-kv", "latent-compression", "hybrid"]
added: 2026-11-27T16:27:09Z
---

# In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents

## One-line thesis
ASTC uses a hybrid Gated-DeltaNet/attention model's recurrent state to turn already-absorbed agent context into soft tokens while keeping exact values as hard tokens, producing reusable KV caches (up to 59.84% fewer attention pairs).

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

> Long-horizon LLM agents play an important role in solving complex and sustained tasks, with ever-growing interaction contexts. However, these accumulated contexts will raise substantial computational cost and obscure key decision-relevant evidence. Existing methods typically train external compressors or context-management agents to rewrite context as shorter hard-token sequences, but such external selection may not align with the LLM's evolving representation and is necessarily lossy. In this paper, we introduce Agentic Soft-Token Compression (ASTC), a training-free compression method using soft tokens within LLM agent for long-horizon tasks. Specifically, ASTC uses the model's native recurrent dynamics to determine the already absorbed information, leveraging the commonly-used hybrid Gated Delta Network (GDN)-attention. It then carries this information forward as agentic soft tokens while retaining exact values as hard tokens. The resulting compact sequence reduces later-layer computation and yields reusable KV caches, extending the savings across the agent's trajectory. Extensive experiments on long-horizon tasks show that ASTC matches or exceeds the uncompressed agent's accuracy with up to 59.84% fewer end-to-end Attention Pairs, while trained compressors require 12.3 to 194.9 times more Attention Pairs per successful task. These findings highlight agentic soft tokens as a model-native way to carry absorbed context forward as the task representation evolves.

