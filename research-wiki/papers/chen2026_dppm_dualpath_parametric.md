---
type: paper
node_id: paper:chen2026_dppm_dualpath_parametric
title: "DPPM: Dual-Path Parametric Memory for Personalized Language Models"
authors: ["Yuhao Chen", "Shuochen Liu", "Jiayao Shi", "Jian Hong", "Chen Cheng", "Xinyun Ding", "Tao Wang", "Ya Li", "Quan Liu", "Tong Xu"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2610.11776"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:25:58Z
---

# DPPM: Dual-Path Parametric Memory for Personalized Language Models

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

> Long-term personalization requires language models to use interaction history to track users' preferences across sessions. Parametric memory encodes this interaction history into model parameters or adapters, reducing the need to include it in the inference context. However, independent context compilation leaves cross-session integration unspecified, while recurrent updates can attenuate earlier evidence. To address these challenges, we propose Dual-Path Parametric Memory (DPPM). Its Evidence path directly pools representations of the interaction history to preserve earlier evidence, while its Delta path sequentially updates an associative state to capture changes. Fusing both outputs produces history-conditioned LoRA adapters that combine evidence accumulation with ordered revision. Across multiple backbones, DPPM outperforms the evaluated baselines, achieving 54.22% on PersonaMem-v2 and 86.79% on PrefEval. These results suggest that DPPM provides a simple and effective design choice for cross-session personalized parametric memory.

