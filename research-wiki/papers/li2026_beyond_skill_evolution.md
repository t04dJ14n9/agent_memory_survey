---
type: paper
node_id: paper:li2026_beyond_skill_evolution
title: "Beyond Skill Evolution: Self-Evolving Context Management Policies for Long-Horizon Agent Harnesses"
authors: ["Weiyuan Li", "Jinghan Xu", "Aili Chen", "Xintao Wang", "Shuang Liang", "Jiaqing Liang", "Deqing Yang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2609.34649"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:06:32Z
---

# Beyond Skill Evolution: Self-Evolving Context Management Policies for Long-Horizon Agent Harnesses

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

> Harness evolution improves LLM agents by learning from execution trajectories, but existing experience- and skill-based methods are less effective on long-horizon tasks. As interactions grow, useful evidence can be buried by redundant or outdated context, making context management itself a key bottleneck. We introduce ContextEvo, a framework that learns a context policy from long-horizon trajectories. ContextEvo reconstructs the model-visible context at key decision points, identifies context-related failures, and applies targeted policy updates. Starting from the open-source Pi-agent harness, ContextEvo improves performance across three long-horizon task benchmarks, achieving results comparable to or better than several prominent agent harnesses, including Codex, OpenCode, and OpenClaw. Additional analyses show that fixed or locally evolved context strategies can fall short under long-horizon information pressure, while our methods adapt to the information demands of each environment.

