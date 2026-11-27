---
type: paper
node_id: paper:kang2025_memory_agent
title: "Memory OS of AI Agent"
authors: ["Jiazheng Kang", "Mingming Ji", "Zhe Zhao", "Ting Bai"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2506.06326"
  doi: null
  s2: null
tags: ["m2-memory", "hierarchical", "memory-os"]
added: 2026-11-27T16:37:41Z
---

# Memory OS of AI Agent

## One-line thesis
MemoryOS organizes personal agent memory into short-, mid- and long-term tiers with FIFO dialogue chains and segmented pages, reporting +49.11% F1 on LoCoMo with GPT-4o-mini.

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

> Large Language Models (LLMs) face a crucial challenge from fixed context windows and inadequate memory management, leading to a severe shortage of long-term memory capabilities and limited personalization in the interactive experience with AI agents. To overcome this challenge, we innovatively propose a Memory Operating System, i.e., MemoryOS, to achieve comprehensive and efficient memory management for AI agents. Inspired by the memory management principles in operating systems, MemoryOS designs a hierarchical storage architecture and consists of four key modules: Memory Storage, Updating, Retrieval, and Generation. Specifically, the architecture comprises three levels of storage units: short-term memory, mid-term memory, and long-term personal memory. Key operations within MemoryOS include dynamic updates between storage units: short-term to mid-term updates follow a dialogue-chain-based FIFO principle, while mid-term to long-term updates use a segmented page organization strategy. Our pioneering MemoryOS enables hierarchical memory integration and dynamic updating. Extensive experiments on the LoCoMo benchmark show an average improvement of 49.11% on F1 and 46.18% on BLEU-1 over the baselines on GPT-4o-mini, showing contextual coherence and personalized memory retention in long conversations. The implementation code is open-sourced at https://github.com/BAI-LAB/MemoryOS.

