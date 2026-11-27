---
type: paper
node_id: paper:rana2026_oblivion_selfadaptive_agentic
title: "Oblivion: Self-Adaptive Agentic Memory Control through Decay-Driven Activation"
authors: ["Ashish Rana", "Chia-Chien Hung", "Qumeng Sun", "Julian Martin Kunkel", "Carolin Lawrence"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2604.00131"
  doi: null
  s2: null
tags: ["m2-memory", "forgetting", "retrieval-gating"]
added: 2026-11-27T16:37:52Z
---

# Oblivion: Self-Adaptive Agentic Memory Control through Decay-Driven Activation

## One-line thesis
Oblivion treats forgetting as decay of accessibility, gating memory reads by agent uncertainty and reinforcing memories that contributed, cutting token cost up to 73% at 120K-token spans.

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

> Human memory adapts through selective forgetting: experiences become less accessible over time but can be reactivated by reinforcement or contextual cues. In contrast, memory-augmented LLM agents rely on "always-on" retrieval and "flat" memory storage, causing high interference and latency as histories grow. We introduce Oblivion, a memory control framework that casts forgetting as decay-driven reductions in accessibility -- not explicit deletion. Oblivion decouples memory control into read and write paths. The read path decides when to consult memory, based on agent uncertainty and memory buffer utility, avoiding redundant always-on access. The write path decides what to strengthen, by reinforcing memories contributing to forming the response. Together, this enables hierarchical memory organization that maintains persistent high-level strategies while dynamically loading details as needed. We evaluate on both static and dynamic long-horizon interaction benchmarks. Oblivion outperforms both direct and memory-augmented baselines, while reducing token cost by up to 73% at 120K interaction spans. These results show that treating memory as a control problem -- deciding when to retrieve and what to reinforce -- is essential for sustaining long-horizon agent performance.

