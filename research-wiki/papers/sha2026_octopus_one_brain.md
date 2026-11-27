---
type: paper
node_id: paper:sha2026_octopus_one_brain
title: "Octopus: One Brain, Many Branches for Latent-KV Multi-Agent Reinforcement Learning"
authors: ["Tianming Sha", "Junnan Li", "Siqi Zhao"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2611.06956"
  doi: null
  s2: null
tags: ["cross-cutting", "c-m-k", "multi-agent", "rl"]
added: 2026-11-27T16:52:16Z
---

# Octopus: One Brain, Many Branches for Latent-KV Multi-Agent Reinforcement Learning

## One-line thesis
Octopus co-designs serving runtime, memory manager and RL so agent episodes run as a GPU-resident DAG over radix cursors (fork/rewind/read_thread), splicing KV only into full-attention layers to protect recurrent working memory; 89.6% KV hit rate.

## Problem / Gap
Serving engines, harnesses and RL trainers run branching deep-search episodes as flat, append-only sequences, so failed detours dilute attention and in-place edits break KV caching and recurrent states. All-layer cache splicing also overwrites hybrid recurrent working memory and triggers hijacking.

## Method
Octopus executes episodes as a GPU-resident DAG over radix cursors with five primitives: fork (shares parent KV prefixes in O(1) with isolated 32K budgets), rewind (restores recurrent checkpoints), read_thread (mounts sibling KV pages in zero copy), and wait and done. Sibling KV pages are spliced only into full-attention layers under monotonic position offsets, while recurrent layers skip mounted spans. For RL, a packed DAG kernel and the DAG-GRPO objective deduplicate shared prefixes via loss masks while keeping mounted KV edges differentiable.

## Key Results
- 89.6% KV hit rate; retains 92.2% of full-text answer information and cuts hijacking 21x (57.9% to 2.7%) with zero new KV pages.
- Cuts rollout-training KL divergence 32x.
- BrowseComp-Plus accuracy under BM25 rises from 26.0% (32K ReAct) and 32.1% (143K GRPO) to 49.6% (+17.5 pts; 51.2% on OpenResearcher), matching o3 (49.3%).

## Assumptions
- A hybrid model with both full-attention and recurrent layers, whose recurrent working memory must be protected from KV splicing.
- Trained on Qwen3.5-4B with binary rewards.

## Limitations / Failure Modes
- Evaluated on deep-search / long-horizon reasoning tasks with one trained model size (Qwen3.5-4B); other tasks and model families (not evaluated in abstract).
- Runtime overhead of DAG management, latency and throughput (not evaluated in abstract).

## Reusable Ingredients
- fork / rewind / read_thread primitives for sharing and restoring agent state via radix-cursor KV prefixes.
- Layer-selective KV splicing (full-attention layers only, monotonic position offsets) to avoid hijacking in hybrid models.
- DAG-GRPO loss masks that deduplicate shared prefixes while keeping mounted KV edges differentiable.

## Open Questions
- Does layer-selective splicing carry over to pure-transformer models without recurrent layers?
- Can the DAG of KV pages persist beyond a single episode as long-term agent memory?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
A concrete co-design of context (branching episodes), memory (sibling KV mounting) and KV cache (radix cursors, layer-selective splicing) under one runtime, which is the joint governance the brief targets. It is a key reference point for the context-memory-cache coupling gap.

## Abstract (original)

> Deep search and long-horizon reasoning unfold as branching trajectories that pursue parallel sub-queries, abandon dead-end detours, and cross-check sibling findings. Yet modern serving engines, harnesses, and RL trainers execute episodes as flat, append-only sequences: stretching a context window leaves failed detours that dilute attention, in-place edits break KV caching and recurrent states, and all-layer cache splicing overwrites hybrid recurrent working memory and triggers hijacking. We introduce Octopus, a co-designed serving runtime, memory manager, and RL framework executing episodes as a GPU-resident DAG over radix cursors (89.6% KV hit rate). Agents coordinate via five primitives: fork shares parent KV prefixes in $O(1)$ with isolated 32K budgets, rewind restores recurrent checkpoints, read_thread mounts sibling KV pages in zero copy, and wait and done synchronize results. Octopus splices sibling KV pages only into full-attention layers under monotonic position offsets while recurrent layers skip mounted spans, retaining 92.2% of full-text answer information and cutting hijacking $21\times$ ($57.9\% \to 2.7\%$) with zero new KV pages. During RL, our packed DAG kernel and DAG-GRPO objective deduplicate shared prefixes via loss masks while keeping mounted KV edges differentiable, cutting rollout-training KL divergence $32\times$ and routing reader gradients into producer KV projections. Trained on Qwen3.5-4B with binary rewards, Octopus self-organizes a commander-worker hierarchy and latent KV mesh, lifting BrowseComp-Plus accuracy under BM25 from 26.0% (32K ReAct) and 32.1% (143K GRPO) to 49.6% (+17.5 pts; 51.2% on OpenResearcher), surpassing 9B context-editing RL (42.5%), matching o3 (49.3%), and outperforming dense-retrieval agents up to $250\times$ larger: Tongyi-DeepResearch (44.5%), DeepSeek-R1 (16.4%), Kimi-K2 (35.4%), GPT-4.1 (36.4%), and Claude 4 Opus (36.8%).

