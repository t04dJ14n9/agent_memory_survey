---
type: paper
node_id: paper:liu2024_droidspeak_cache_sharing
title: "DroidSpeak: KV Cache Sharing for Cross-LLM Communication and Multi-LLM Serving"
authors: ["Yuhan Liu", "Yuyang Huang", "Jiayi Yao", "Shaoting Feng", "Zhuohan Gu", "Kuntai Du", "Hanchen Li", "Yihua Cheng", "Junchen Jiang", "Shan Lu", "Madan Musuvathi", "Esha Choukse"]
year: 2024
venue: "arXiv"
external_ids:
  arxiv: "2411.02820"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:06:32Z
---

# DroidSpeak: KV Cache Sharing for Cross-LLM Communication and Multi-LLM Serving

## One-line thesis
_TODO: fill in after reading._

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

> Compound AI systems, such as agentic systems, are an emerging trend in large-scale enterprise settings, with multiple LLMs specialized for different users, tasks, and/or roles working together. In these scenarios, different models often process inputs that share the same context prefix. Although much work was done in the past to enable the reuse of prefix KV caches across inputs for a single model, how to enable one model to reuse the prefix KV caches of a different model remains an open question. We introduce DroidSpeak, the first distributed LLM inference system that enables KV cache reuse across distributed nodes running inference of different LLMs, so long as the LLMs have the same architecture. We present the first study that aims at understanding the impact of sharing KV caches across different LLMs, and if/when such sharing affects quality. Inspired by the findings, we present DroidSpeak, which selectively recomputes a few layers of the KV cache produced by another LLM and reuses the remaining layers, with negligible quality loss. Moreover, carefully pipelining the layer-wise re-computation and the loading of reused KV cache further improves the inference performance. Experiments on diverse datasets and model pairs demonstrate that DroidSpeak achieves up to 4x throughput improvement and about 3.1x faster prefill (time to first token), with negligible loss of quality in F1 scores, Rouge-L or code similarity score, compared to the baseline which does not allow any sharing across models.

