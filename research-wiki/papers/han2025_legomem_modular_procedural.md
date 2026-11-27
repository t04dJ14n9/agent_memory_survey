---
type: paper
node_id: paper:han2025_legomem_modular_procedural
title: "LEGOMem: Modular Procedural Memory for Multi-agent LLM Systems for Workflow Automation"
authors: ["Dongge Han", "Camille Couturier", "Daniel Madrigal Diaz", "Xuchao Zhang", "Victor Rühle", "Saravan Rajmohan"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2510.04851"
  doi: null
  s2: null
tags: ["m2-memory", "procedural", "multi-agent"]
added: 2026-11-27T16:59:02Z
---

# LEGOMem: Modular Procedural Memory for Multi-agent LLM Systems for Workflow Automation

## One-line thesis
LEGOMem decomposes past trajectories into modular procedural memory units allocated across orchestrator and task agents; on OfficeBench orchestrator memory aids decomposition and agent memory aids execution (AAMAS 2026 per OpenAlex DOI 10.65109/vlua1303).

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

> We introduce LEGOMem, a modular procedural memory framework for multi-agent large language model (LLM) systems in workflow automation. LEGOMem decomposes past task trajectories into reusable memory units and flexibly allocates them across orchestrators and task agents to support planning and execution. To explore the design space of memory in multi-agent systems, we use LEGOMem as a lens and conduct a systematic study of procedural memory in multi-agent systems, examining where memory should be placed, how it should be retrieved, and which agents benefit most. Experiments on the OfficeBench benchmark show that orchestrator memory is critical for effective task decomposition and delegation, while fine-grained agent memory improves execution accuracy. We find that even teams composed of smaller language models can benefit substantially from procedural memory, narrowing the performance gap with stronger agents by leveraging prior execution traces for more accurate planning and tool use. These results position LEGOMem as both a practical framework for memory-augmented agent systems and a research tool for understanding memory design in multi-agent workflow automation.

