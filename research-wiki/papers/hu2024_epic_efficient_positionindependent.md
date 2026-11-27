---
type: paper
node_id: paper:hu2024_epic_efficient_positionindependent
title: "EPIC: Efficient Position-Independent Caching for Serving Large Language Models"
authors: ["Junhao Hu", "Wenrui Huang", "Weidong Wang", "Haoyi Wang", "Tiancheng Hu", "Qin Zhang", "Hao Feng", "Xusheng Chen", "Yizhou Shan", "Tao Xie"]
year: 2024
venue: "arXiv"
external_ids:
  arxiv: "2410.15332"
  doi: null
  s2: null
tags: []
added: 2026-11-27T17:06:32Z
---

# EPIC: Efficient Position-Independent Caching for Serving Large Language Models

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

> Large Language Models (LLMs) show great capabilities in a wide range of applications, but serving them efficiently becomes increasingly challenging as requests (prompts) become more complex. Context caching improves serving performance by reusing Key-Value (KV) vectors, the intermediate representations of tokens that are repeated across requests. However, existing context caching requires exact prefix matches across requests, limiting reuse cases in settings such as few-shot learning and retrieval-augmented generation, where immutable content (e.g., documents) remains unchanged across requests but is preceded by varying prefixes. Position-Independent Caching (PIC) addresses this issue by enabling modular reuse of the KV vectors regardless of prefixes. We formalize PIC and advance prior work by introducing EPIC, a serving system incorporating our new LegoLink algorithm, which mitigates the inappropriate "attention sink" effect at every document beginning, to maintain accuracy with minimal computation. Experiments show that EPIC achieves up to 8x improvements in Time-To-First-Token (TTFT) and 7x throughput gains over existing systems, with negligible or no accuracy loss.

