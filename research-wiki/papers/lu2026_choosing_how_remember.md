---
type: paper
node_id: paper:lu2026_choosing_how_remember
title: "Choosing How to Remember: Adaptive Memory Structures for LLM Agents"
authors: ["Mingfei Lu", "Mengjia Wu", "Feng Liu", "Jiawei Xu", "Weikai Li", "Haoyang Wang", "Zhengdong Hu", "Ying Ding", "Yizhou Sun", "Jie Lu", "Yi Zhang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2602.14038"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:06:32Z
---

# Choosing How to Remember: Adaptive Memory Structures for LLM Agents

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

> Memory is critical for enabling large language model (LLM) based agents to maintain coherent behavior over long-horizon interactions. However, existing agent memory systems suffer from two key gaps: they rely on a one-size-fits-all memory structure and do not model memory structure selection as a context-adaptive decision, limiting their ability to handle heterogeneous interaction patterns and resulting in suboptimal performance. We propose a unified framework, FluxMem, that enables adaptive memory organization for LLM agents. Our framework equips agents with multiple complementary memory structures. It explicitly learns to select among these structures based on interaction-level features, using offline supervision derived from downstream response quality and memory utilization. To support robust long-horizon memory evolution, we further introduce a three-level memory hierarchy and a Beta Mixture Model-based probabilistic gate for distribution-aware memory fusion, replacing brittle similarity thresholds. Experiments on two long-horizon benchmarks, PERSONAMEM and LoCoMo, demonstrate that our method achieves average improvements of 9.18% and 6.14%.

