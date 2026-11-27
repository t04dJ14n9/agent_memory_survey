---
type: paper
node_id: paper:qian2026_biomemart_biometricaware_cache
title: "BIO-MEMART: Biometric-Aware KV Cache Memory for Multi-User LLM Agents"
authors: ["Yanhong Qian", "Xuanying He", "Qingguo Meng", "Shihao Ding", "Xingbo Dong", "Zhe Jin"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2609.08566"
  doi: null
  s2: null
tags: ["cross-cutting", "m-k", "access-control"]
added: 2026-11-27T16:53:00Z
---

# BIO-MEMART: Biometric-Aware KV Cache Memory for Multi-User LLM Agents

## One-line thesis
BIO-MEMART treats stored KV blocks as long-term agent memory and gates their reuse by biometric identity in multi-user deployments.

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

> KV cache is evolving from a serving optimization into an external memory substrate for long-term LLM agents. In a shared multi-user deployment, however, reusable KV blocks introduce a missing access-control question: semantic relevance alone cannot determine whether a memory block is authorized for the current physical user. We propose Bio-MemArt, a biometric-aware KV-cache memory framework for multi-user LLM agents. Bio-MemArt attaches a normalized biometric template to each stored KV memory block, filters the shared memory pool with the current user's biometric probe, and then runs the original MemArt retrieval and KV reuse pipeline only inside the authorized candidate pool. This design preserves latent-space retrieval, direct cache reuse, and decoupled position encoding while adding physical-user access control to shared KV memory. We evaluate Bio-MemArt under Owner and Non-owner query conditions on long-term dialogue QA with face and palmprint benchmarks. Across face benchmarks, the average owner and non-owner biometric success rates are 95.71% and 0.86%; across palmprint benchmarks, they are 97.60% and 2.00%. In the efficiency study, average prefill tokens drop from 18,781.96 under full-context prompting to 28.57 with Bio-MemArt, showing that biometric gating preserves the low-token operating regime of KV-cache memory.

