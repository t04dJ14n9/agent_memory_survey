---
type: paper
node_id: paper:zhang2026_metis_memory_foundation
title: "Metis: Memory Foundation Model"
authors: ["Zeyu Zhang", "Ziliang Guo", "Yihang Sun", "Xichong Zhang", "Xixuan Hao", "Zehao Lin", "Yang Zhang", "Xiaoyan Zhao", "Tong Shen", "Bo Tang", "Zhi-Qin John Xu", "Junchi Yan", "Haofen Wang", "Xu Chen", "Feiyu Xiong", "Zhiyu Li", "Tat-Seng Chua"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2607.26760"
  doi: null
  s2: null
tags: ["agent-memory", "intrinsic-memory", "seed:native_memory"]
added: 2026-11-27T16:05:04Z
---

# Metis: Memory Foundation Model

## One-line thesis
Metis introduces a prototype memory foundation model with a persistent backbone memory state updated via gradient-free forward passes and accessed through memory attention.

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

> Recent advances in AI agents have increasingly internalized native capabilities into their underlying foundation models, giving rise to multimodal foundation models and large reasoning models. However, agent memory is still primarily implemented through external modules, leaving the native memory capability largely unexplored. In this paper, we take a first step toward this direction by introducing memory foundation models, which empower foundation models with native memory capabilities. We formalize native memory from two perspectives: a persistent and dynamically evolving memory state within the backbone, and native memory procedures that autonomously store and utilize information through model computation. We show that native memory offers advantages in architecture, end-to-end optimization, and efficiency. Based on this formulation, we propose Metis, the first prototype of memory foundation models. Metis introduces a new architecture that equips a foundation model with a native memory state, allowing historical information to be compressed into the model and accessed through memory attention. We construct large-scale memory-specific training data and introduce multiple optimization objectives to acquire these native memory procedures through mid-training. The online memory maintenance of Metis is gradient-free, and the memory update requires only a forward pass. At inference time, all learned model weights remain frozen, while the native memory states are autonomously transformed through standard forward computation. Through extensive experiments, we show that Metis exhibits native memory capabilities and further provide a detailed analysis of its strengths, limitations, and behaviors. To facilitate future research on memory foundation models, we release our project and model checkpoints.

