---
type: paper
node_id: paper:wang2025_memα_learning_memory
title: "Mem-α: Learning Memory Construction via Reinforcement Learning"
authors: ["Yu Wang", "Ryuichi Takanobu", "Zhiqi Liang", "Yuzhen Mao", "Yuanzhe Hu", "Julian McAuley", "Xiaojian Wu"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2509.25911"
  doi: null
  s2: null
tags: ["m2-memory", "rl", "memory-construction"]
added: 2026-11-27T16:36:59Z
---

# Mem-α: Learning Memory Construction via Reinforcement Learning

## One-line thesis
Mem-alpha trains agents with RL to build core, episodic and semantic memory via tools, generalizing from 30k-token training to >400k-token streams.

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

> Large language model (LLM) agents are constrained by limited context windows, necessitating external memory systems for long-term information understanding. Current memory-augmented agents typically depend on pre-defined instructions and tools for memory updates. However, language models may lack the ability to determine which information to store, how to structure it, and when to update it, especially as memory systems become more complex. This results in suboptimal memory construction and information loss. To this end, we propose Mem-alpha, a reinforcement learning framework that trains agents to effectively manage complex memory systems through interaction and feedback. We also construct a specialized training dataset spanning diverse multi-turn interaction patterns paired with comprehensive evaluation questions designed to teach effective memory management. During training, agents process sequential information chunks, learn to extract and store relevant content, then update the memory system. The reward signal derives from downstream question-answering accuracy over the full interaction history, directly optimizing for memory construction. To illustrate the effectiveness of our training framework, we design a memory architecture comprising core, episodic, and semantic components, equipped with multiple tools for memory operations. Empirical evaluation demonstrates that Mem-alpha achieves significant improvements over existing memory-augmented agent baselines. Despite being trained exclusively on instances with a maximum length of 30k tokens, our agents exhibit remarkable generalization to sequences exceeding 400k tokens, over 13x the training length, highlighting the robustness of Mem-alpha.

