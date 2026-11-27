---
type: paper
node_id: paper:bian2026_tokendance_scaling_multiagent
title: "TokenDance: Scaling Multi-Agent LLM Serving via Collective KV Cache Sharing"
authors: ["Zhuohang Bian", "Feiyang Wu", "Chengrui Zhang", "Hangcheng Dong", "Yun Liang", "Youwei Zhuo"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2604.03143"
  doi: null
  s2: null
tags: ["m3-kv", "multi-agent", "sharing"]
added: 2026-11-27T16:47:22Z
---

# TokenDance: Scaling Multi-Agent LLM Serving via Collective KV Cache Sharing

## One-line thesis
TokenDance shares KV collectively across multi-agent All-Gather rounds and stores sibling caches as block-sparse diffs from a master copy (11-17x compression).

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

> Multi-agent LLM applications organize execution in synchronized rounds where a central scheduler gathers outputs from all agents and redistributes the combined context. This All-Gather communication pattern creates massive KV Cache redundancy, because every agent's prompt contains the same shared output blocks, yet existing reuse methods fail to exploit it efficiently. We present TokenDance, a system that scales the number of concurrent agents by exploiting the All-Gather pattern for collective KV Cache sharing. TokenDance's KV Collector performs KV Cache reuse over the full round in one collective step, so the cost of reusing a shared block is paid once regardless of agent count. Its Diff-Aware Storage encodes sibling caches as block-sparse diffs against a single master copy, achieving 11-17x compression on representative workloads. Evaluation on GenerativeAgents and AgentSociety shows that TokenDance supports up to 2.7x more concurrent agents than vLLM with prefix caching under SLO requirement, reduces per-agent KV Cache storage by up to 17.5x, and achieves up to 1.9x prefill speedup over per-request position-independent caching.

