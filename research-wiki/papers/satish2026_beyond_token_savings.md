---
type: paper
node_id: paper:satish2026_beyond_token_savings
title: "Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents"
authors: ["Ritul Satish", "Prasoon Sinha", "Akiho Kawada", "Neeraja J. Yadwadkar"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2609.32961"
  doi: null
  s2: null
tags: ["m1-context", "analysis"]
added: 2026-11-27T16:27:04Z
---

# Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents

## One-line thesis
Across ~35,000 runs on SWE-bench Verified and Terminal-Bench, separating what/when/how-much compression shows that fewer tokens need not mean faster or cheaper agents (1/3 tokens can take 20-80% longer).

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

> As LLM agents tackle longer tasks, they increasingly compress growing histories of reasoning, actions, and tool outputs. Compression can reduce token use, but it also changes the information available for later decisions. Existing agentic harnesses bundle decisions about what to compress, when to compress, and how much to remove into fixed policies. A systematic characterization is needed to disentangle these decisions and reveal how each affects task success and execution cost. We systematically vary these decisions across three open-weight models on SWE-bench Verified and Terminal-Bench 1.0. Across nearly 35,000 agent runs, we measure task success, token use, end-to-end latency, and estimated cost. We find that fewer tokens need not mean faster or cheaper execution: on Terminal-Bench with Qwen, policies using roughly one-third as many tokens can take 20-80% longer than the uncompressed agent. Policies with similar overall success can solve different tasks, while the same policy can perform quite differently across models. Our results motivate evaluating compression by its effects on agent execution and tailoring policies to the task, model, and workload.

