---
type: paper
node_id: paper:ouyang2025_reasoningbank_scaling_agent
title: "ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory"
authors: ["Siru Ouyang", "Jun Yan", "I-Hung Hsu", "Yanfei Chen", "Ke Jiang", "Zifeng Wang", "Rujun Han", "Long T. Le", "Samira Daruki", "Xiangru Tang", "Vishy Tirumalashetty", "George Lee", "Mahsan Rofouei", "Hangfei Lin", "Jiawei Han", "Chen-Yu Lee", "Tomas Pfister"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2509.25140"
  doi: null
  s2: null
tags: ["m2-memory", "experience-memory", "self-evolving"]
added: 2026-11-27T16:36:33Z
---

# ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory

## One-line thesis
ReasoningBank distils generalizable reasoning strategies from self-judged successful and failed experiences and retrieves them at test time; MaTTS scales experience generation.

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

> With the growing adoption of large language model agents in persistent real-world roles, they naturally encounter continuous streams of tasks. A key limitation, however, is their failure to learn from the accumulated interaction history, forcing them to discard valuable insights and repeat past errors. We propose ReasoningBank, a novel memory framework that distills generalizable reasoning strategies from an agent's self-judged successful and failed experiences. At test time, an agent retrieves relevant memories from ReasoningBank to inform its interaction and then integrates new learnings back, enabling it to become more capable over time. Building on this powerful experience learner, we further introduce memory-aware test-time scaling (MaTTS), which accelerates and diversifies this learning process by scaling up the agent's interaction experience. By allocating more compute to each task, the agent generates abundant, diverse experiences that provide rich contrastive signals for synthesizing higher-quality memory. The better memory in turn guides more effective scaling, establishing a powerful synergy between memory and test-time scaling. Across web browsing and software engineering benchmarks, ReasoningBank consistently outperforms existing memory mechanisms that store raw trajectories or only successful task routines, improving both effectiveness and efficiency; MaTTS further amplifies these gains. These findings establish memory-driven experience scaling as a new scaling dimension, enabling agents to self-evolve with emergent behaviors naturally arise. Our code can be found at https://github.com/google-research/reasoning-bank.

