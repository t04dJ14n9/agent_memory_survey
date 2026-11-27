---
type: paper
node_id: paper:feng2026_agentswing_adaptive_parallel
title: "AgentSwing: Adaptive Parallel Context Management Routing for Long-Horizon Web Agents"
authors: ["Zhaopeng Feng", "Liangcai Su", "Zhen Zhang", "Xinyu Wang", "Xiaotian Zhang", "Xiaobin Wang", "Runnan Fang", "Qi Zhang", "Baixuan Li", "Shihao Cai", "Rui Ye", "Hui Chen", "Jiang Yong", "Joey Tianyi Zhou", "Chenxiong Qian", "Pengjun Xie", "Bryan Hooi", "Zuozhu Liu", "Jingren Zhou"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2603.27490"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:06:32Z
---

# AgentSwing: Adaptive Parallel Context Management Routing for Long-Horizon Web Agents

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

> As large language models (LLMs) evolve into autonomous agents for long-horizon information-seeking, managing finite context capacity has become a critical bottleneck. Existing context management methods typically commit to a single fixed strategy throughout the entire trajectory. Such static designs may work well in some states, but they cannot adapt as the usefulness and reliability of the accumulated context evolve during long-horizon search. To formalize this challenge, we introduce a probabilistic framework that characterizes long-horizon success through two complementary dimensions: search efficiency and terminal precision. Building on this perspective, we propose AgentSwing, a state-aware adaptive parallel context management routing framework. At each trigger point, AgentSwing expands multiple context-managed branches in parallel and uses lookahead routing to select the most promising continuation. Experiments across diverse benchmarks and agent backbones show that AgentSwing consistently outperforms strong static context management methods, often matching or exceeding their performance with up to $3\times$ fewer interaction turns while also improving the ultimate performance ceiling of long-horizon web agents. Beyond the empirical gains, the proposed probabilistic framework provides a principled lens for analyzing and designing future context management strategies for long-horizon agents.

