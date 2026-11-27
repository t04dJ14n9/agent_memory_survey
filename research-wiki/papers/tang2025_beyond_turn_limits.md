---
type: paper
node_id: paper:tang2025_beyond_turn_limits
title: "Beyond Turn Limits: Training Deep Search Agents with Dynamic Context Window"
authors: ["Qiaoyu Tang", "Hao Xiang", "Le Yu", "Bowen Yu", "Yaojie Lu", "Xianpei Han", "Le Sun", "WenJuan Zhang", "Pengbo Wang", "Shixuan Liu", "Zhenru Zhang", "Jianhong Tu", "Hongyu Lin", "Junyang Lin"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2510.08276"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:06:32Z
---

# Beyond Turn Limits: Training Deep Search Agents with Dynamic Context Window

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

> While recent advances in reasoning models have demonstrated cognitive behaviors through reinforcement learning, existing approaches struggle to invoke deep reasoning capabilities in multi-turn agents with long-horizon interactions. We propose DeepMiner, a novel framework that elicits such abilities by introducing high-difficulty training tasks and dynamic context window. DeepMiner presents a reverse construction method to generate complex but verifiable question-answer pairs from authentic web sources, which ensures the challenge and reliability of training data while injecting cognitive capabilities into multi-turn reasoning scenarios. We further design an elegant yet effective dynamic context management strategy for both training and inference, utilizing sliding window mechanisms while eliminating the dependency on external summarization models, thereby efficiently empowering the model to handle continuously expanding long-horizon contexts. Through reinforcement learning on Qwen3-32B, we develop DeepMiner-32B, which achieves substantial performance improvements across multiple search agent benchmarks. DeepMiner attains 33.5% accuracy on BrowseComp-en, surpassing the previous best open-source agent by almost 20 percentage points, and demonstrates consistent improvements on BrowseComp-zh, XBench-DeepSearch, and GAIA. Notably, our dynamic context management enables sustained interactions of nearly 100 turns within standard 32k context length, effectively addressing the context limitations that constrain existing multi-turn interaction systems.

