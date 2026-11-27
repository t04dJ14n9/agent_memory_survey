---
type: paper
node_id: paper:kriuk2025_qkvcomm_efficient_multiagent
title: "Q-KVComm: Efficient Multi-Agent Communication Via Adaptive KV Cache Compression"
authors: ["Boris Kriuk", "Logic Ng"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2512.17914"
  doi: null
  s2: null
tags: ["m3-kv", "multi-agent", "quantization", "kv-communication"]
added: 2026-11-27T16:59:06Z
---

# Q-KVComm: Efficient Multi-Agent Communication Via Adaptive KV Cache Compression

## One-line thesis
Q-KVComm transmits compressed KV caches between agents with sensitivity-based layer-wise quantization, hybrid fact extraction and cross-architecture calibration.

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

> Multi-agent Large Language Model (LLM) systems face a critical bottleneck: redundant transmission of contextual information between agents consumes excessive bandwidth and computational resources. Traditional approaches discard internal semantic representations and transmit raw text, forcing receiving agents to recompute similar representations from scratch. We introduce Q-KVComm, a new protocol that enables direct transmission of compressed key-value (KV) cache representations between LLM agents. Q-KVComm combines three key innovations: (1) adaptive layer-wise quantization that allocates variable bit-widths based on sensitivity profiling, (2) hybrid information extraction that preserves critical facts across content domains, and (3) heterogeneous model calibration establishing cross-architecture communication. Extensive experiments across three diverse question-answering datasets demonstrate that Q-KVComm achieves 5-6x compression ratios while maintaining semantic fidelity, with coherence quality scores above 0.77 across all scenarios. The protocol exhibits robust performance across model sizes (1.1B-1.5B parameters) and adapts to real-world applications including conversational QA and multi-hop reasoning. Our work establishes a new paradigm for LLM agent communication, shifting from text-based to representation-based information exchange.

