---
type: paper
node_id: paper:li2025_efficient_multiadapter_llm
title: "Efficient Multi-Adapter LLM Serving via Cross-Model KV-Cache Reuse with Activated LoRA"
authors: ["Allison Li", "Kristjan Greenewald", "Thomas Parnell", "Navid Azizan"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2512.17910"
  doi: null
  s2: null
tags: ["kv-cache", "multi-turn", "adapter-switching", "seed:engram_serving"]
added: 2026-11-27T16:05:22Z
---

# Efficient Multi-Adapter LLM Serving via Cross-Model KV-Cache Reuse with Activated LoRA

## One-line thesis
Extending vLLM with Activated LoRA (aLoRA), base-aligned block hashing, and activation-aware masking enables cross-model KV-cache reuse across multi-turn adapter pipelines with up to 58x lower end-to-end latency.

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

> Modern large language model (LLM) systems increasingly rely on multi-turn pipelines that are composed of multiple task-specific adapters, yet existing serving frameworks remain inefficient, incurring substantial recomputation overhead when switching between adapters. We present the first LLM serving engine that supports cross-model prefix cache reuse between base and adapted models via Activated LoRA (aLoRA), enabling efficient and fine-grained adapter switching during inference. Our design extends the vLLM framework by introducing base-aligned block hashing and activation-aware masking within the model execution path, permitting cache reuse across models while preserving compatibility with existing serving engine optimizations. Integrated into a production-grade inference stack, this approach supports dynamic adapter activation without excessive key-value tensor recomputation. Evaluation across representative multi-turn, multi-adapter pipelines demonstrates up to 58x end-to-end latency reduction and over 100x time-to-first-token improvement relative to standard LoRA baselines, with benefits that scale with model size and sequence length and manifest across all stages of the request lifecycle. This work bridges parameter-efficient model adaptation with high-performance serving, providing the first complete realization of cross-model KV-cache reuse in modern LLM inference engines.

