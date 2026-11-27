---
type: paper
node_id: paper:wang2024_agent_workflow_memory
title: "Agent Workflow Memory"
authors: ["Zora Zhiruo Wang", "Jiayuan Mao", "Daniel Fried", "Graham Neubig"]
year: 2024
venue: "arXiv"
external_ids:
  arxiv: "2409.07429"
  doi: null
  s2: null
tags: ["m2-memory", "skill-memory", "procedural"]
added: 2026-11-27T16:37:37Z
---

# Agent Workflow Memory

## One-line thesis
Agent Workflow Memory induces reusable workflows from past trajectories offline or online and selectively supplies them, raising relative success 24.6% on Mind2Web and 51.1% on WebArena.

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

> Despite the potential of language model-based agents to solve real-world tasks such as web navigation, current methods still struggle with long-horizon tasks with complex action trajectories. In contrast, humans can flexibly solve complex tasks by learning reusable task workflows from past experiences and using them to guide future actions. To build agents that can similarly benefit from this process, we introduce Agent Workflow Memory (AWM), a method for inducing commonly reused routines, i.e., workflows, and selectively providing workflows to the agent to guide subsequent generations. AWM flexibly applies to both offline and online scenarios, where agents induce workflows from training examples beforehand or from test queries on the fly. We experiment on two major web navigation benchmarks -- Mind2Web and WebArena -- that collectively cover 1000+ tasks from 200+ domains across travel, shopping, and social media, among others. AWM substantially improves the baseline results by 24.6% and 51.1% relative success rate on Mind2Web and WebArena while reducing the number of steps taken to solve WebArena tasks successfully. Furthermore, online AWM robustly generalizes in cross-task, website, and domain evaluations, surpassing baselines from 8.9 to 14.0 absolute points as train-test task distribution gaps widen.

