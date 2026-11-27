---
type: paper
node_id: paper:kang2026_thunderagent_simple_fast
title: "ThunderAgent: A Simple, Fast and Program-Aware Agentic Inference System"
authors: ["Hao Kang", "Ziyang Li", "Weili Xu", "Xinyu Yang", "Yinfang Chen", "Junxiong Wang", "Beidi Chen", "Tushar Krishna", "Chenfeng Xu", "Simran Arora"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2602.13692"
  doi: null
  s2: null
tags: ["m3-kv", "scheduling", "agent-program"]
added: 2026-11-27T16:47:30Z
---

# ThunderAgent: A Simple, Fast and Program-Aware Agentic Inference System

## One-line thesis
ThunderAgent models agent workflows as LLM Programs spanning KV caches, system state and tool assets, scheduling them to raise KV hit rates (1.5-3.6x serving throughput).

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

> Large language models(LLMs) are now used to power complex multi-turn agentic workflows. Existing systems run agentic inference by loosely assembling isolated components: an LLM inference engine (e.g., vLLM) and a tool orchestrator (e.g., Kubernetes). Although agentic workflows involve multiple LLM and tool requests, these systems schedule and allocate resources separately on a per-request basis, without end-to-end knowledge of the workflow. This leads to sub-optimal management of KV cache and tool execution environments. To address the challenges, we propose ThunderAgent, a fast, simple, and program-aware agentic inference system. We first abstract agentic workflows as LLM Programs, enabling a unified view of heterogeneous resources, including KV caches, system states, and external tool assets such as disk memory and network ports. Built upon this abstraction, ThunderAgent introduces a program-aware scheduler and a tool resource manager designed to maximize KV cache hit rates, mitigate memory imbalances, and enable asynchronous environment preparation. Evaluations across coding, routing, and scientific discovery agents demonstrate that ThunderAgent achieves 1.5-3.6x throughput improvements in serving, 1.8-3.9x in RL rollout, and up to 4.2x disk memory savings compared to state-of-the-art inference systems. To facilitate reproducibility and support future development, we open-source the system implementations of the whole ThunderAgent at: https://github.com/Agentic-Kinetics/ThunderAgent.

