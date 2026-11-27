---
type: paper
node_id: paper:wu2026_dualpath_breaking_storage
title: "DualPath: Breaking the Storage Bandwidth Bottleneck in Agentic LLM Inference"
authors: ["Yongtong Wu", "Shaoyuan Chen", "Yinmin Zhong", "Rilin Huang", "Yixuan Tan", "Wentao Zhang", "Liyue Zhang", "Shangyan Zhou", "Yuxuan Liu", "Shunfeng Zhou", "Mingxing Zhang", "Xin Jin", "Panpan Huang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2602.21548"
  doi: null
  s2: null
tags: ["m3-kv", "distributed", "disaggregated", "storage-io"]
added: 2026-11-27T16:58:59Z
---

# DualPath: Breaking the Storage Bandwidth Bottleneck in Agentic LLM Inference

## One-line thesis
DualPath adds a storage-to-decode KV-Cache loading path (then RDMA to prefill engines) plus a global scheduler for disaggregated agentic inference; up to 1.87x offline and 1.96x average online throughput. Published at ACM SIGCOMM 2026 (DOI 10.1145/3789240.3829159) under the title 'DualPath: Accelerating Agentic LLM Inference by Harvesting Disaggregated KV-Cache Storage I/O'.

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

> The performance of multi-turn, agentic LLM inference is increasingly dominated by KV-Cache storage I/O rather than computation. In prevalent disaggregated architectures, loading the massive KV-Cache from external storage creates a fundamental imbalance: storage NICs on prefill engines become bandwidth-saturated, while those on decoding engines remain idle. This asymmetry severely constrains overall system throughput. We present DualPath, an inference system that breaks this bottleneck by introducing dual-path KV-Cache loading. Beyond the traditional storage-to-prefill path, DualPath enables a novel storage-to-decode path, in which the KV-Cache is loaded into decoding engines and then efficiently transferred to prefill engines via RDMA over the compute network. DualPath combines this optimized data path -- which inherently avoids network congestion and avoids interference with latency-critical model execution communications -- with a global scheduler that dynamically balances load across prefill and decode engines. Our evaluation on three models with production agentic workloads demonstrates that DualPath improves offline inference throughput by up to 1.87$\times$ on our in-house inference system. It can also improve online serving throughput by an average factor of 1.96$\times$ without violating SLO.

