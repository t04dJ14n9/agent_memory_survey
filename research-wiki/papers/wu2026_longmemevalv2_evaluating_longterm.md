---
type: paper
node_id: paper:wu2026_longmemevalv2_evaluating_longterm
title: "LongMemEval-V2: Evaluating Long-Term Agent Memory Toward Experienced Colleagues"
authors: ["Di Wu", "Zixiang Ji", "Asmi Kawatkar", "Bryan Kwan", "Jia-Chen Gu", "Nanyun Peng", "Kai-Wei Chang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2605.12493"
  doi: null
  s2: null
tags: ["m2-memory", "benchmark", "web-agent"]
added: 2026-11-27T16:38:07Z
---

# LongMemEval-V2: Evaluating Long-Term Agent Memory Toward Experienced Colleagues

## One-line thesis
LongMemEval-V2 tests whether memory systems internalize environment-specific web-agent experience (451 questions, up to 500 trajectories); a file-plus-coding-agent memory reaches 72.5%.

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

> Long-term memory is crucial for agents in specialized web environments, where success depends on recalling interface affordances, state dynamics, workflows, and recurring failure modes. However, existing memory benchmarks for agents mostly focus on user histories, short traces, or downstream task success, leaving open how to directly evaluate whether memory systems effectively internalize environment-specific experience. To address this gap, we introduce LongMemEval-V2 (LME-V2), a benchmark for evaluating whether memory systems can help agents acquire the experience needed to become knowledgeable colleagues in customized environments. LME-V2 contains 451 manually curated questions covering five core memory abilities for web agents: static state recall, dynamic state tracking, workflow knowledge, environment gotchas, and premise awareness. Questions are paired with history trajectories containing up to 500 trajectories and 115M tokens. We use a context gathering formulation: memory systems consume history trajectories and return compact evidence for downstream question answering. We propose a suite of two memory methods: AgentRunbook-R, an efficient RAG-based memory with knowledge pools for raw state observations, events, and strategy notes, and AgentRunbook-C, which stores trajectories as files and invokes a coding agent to gather evidence in an augmented sandbox. Experiments show that AgentRunbook-C achieves the best performance with 72.5% average accuracy, outperforming the strongest RAG baseline (48.5%) and the off-the-shelf coding agent baseline (69.3%). Despite the strong performance gains, coding agent based methods have high latency costs. While AgentRunbook-C advances the accuracy-latency Pareto frontier, substantial room for improvement remains. Together, these results establish LME-V2 as a challenging testbed for developing long-term memory systems for environment experience.

