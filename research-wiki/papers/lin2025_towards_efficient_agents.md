---
type: paper
node_id: paper:lin2025_towards_efficient_agents
title: "Towards Efficient Agents: A Co-Design of Inference Architecture and System"
authors: ["Weizhe Lin", "Hui-Ling Zhen", "Shuai Yang", "Xian Wang", "Renxi Liu", "Hanting Chen", "Wangze Zhang", "Chuansai Zhou", "Yiming Li", "Chen Chen", "Xing Li", "Zhiyuan Yang", "Xiaosong Li", "Xianzhi Yu", "Zhenhua Dong", "Mingxuan Yuan", "Yunhe Wang"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2512.18337"
  doi: null
  s2: null
tags: ["cross-cutting", "c-m-k", "co-design"]
added: 2026-11-27T16:52:23Z
---

# Towards Efficient Agents: A Co-Design of Inference Architecture and System

## One-line thesis
AgentInfer co-designs agent inference architecture and system: dual-model reasoning, cache-aware scheduling, speculative decoding from multi-session semantic memory, and asynchronous memory compression (1.8-2.5x speedup).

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

> The rapid development of large language model (LLM)-based agents has unlocked new possibilities for autonomous multi-turn reasoning and tool-augmented decision-making. However, their real-world deployment is hindered by severe inefficiencies that arise not from isolated model inference, but from the systemic latency accumulated across reasoning loops, context growth, and heterogeneous tool interactions. This paper presents AgentInfer, a unified framework for end-to-end agent acceleration that bridges inference optimization and architectural design. We decompose the problem into four synergistic components: AgentCollab, a hierarchical dual-model reasoning framework that balances large- and small-model usage through dynamic role assignment; AgentSched, a cache-aware hybrid scheduler that minimizes latency under heterogeneous request patterns; AgentSAM, a suffix-automaton-based speculative decoding method that reuses multi-session semantic memory to achieve low-overhead inference acceleration; and AgentCompress, a semantic compression mechanism that asynchronously distills and reorganizes agent memory without disrupting ongoing reasoning. Together, these modules form a Self-Evolution Engine capable of sustaining efficiency and cognitive stability throughout long-horizon reasoning tasks. Experiments on the BrowseComp-zh and DeepDiver benchmarks demonstrate that through the synergistic collaboration of these methods, AgentInfer reduces ineffective token consumption by over 50%, achieving an overall 1.8-2.5 times speedup with preserved accuracy. These results underscore that optimizing for agentic task completion-rather than merely per-token throughput-is the key to building scalable, efficient, and self-improving intelligent systems.

