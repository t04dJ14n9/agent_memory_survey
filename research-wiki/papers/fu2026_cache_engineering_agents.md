---
type: paper
node_id: paper:fu2026_cache_engineering_agents
title: "Cache Engineering for Agents"
authors: ["Tianyu Fu", "Ruoxi Wang", "Zihan Min", "Zhongqi Ren", "Zhihao Li", "Tengxuan Liu", "Shengxu Mu", "Hanling Zhang", "Yu Wang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2610.28577"
  doi: null
  s2: null
tags: ["m3-kv", "m1-context", "named-system", "cache-operations", "cross-cutting"]
added: 2026-11-27T16:45:22Z
---

# Cache Engineering for Agents

## One-line thesis
Cache Engineering lets agents drop KV spans from attention and re-position retained keys instead of rewriting the trajectory, served by the AKV engine that tracks history-dependent cache states (-27.7% cost vs threshold summarization).

## Problem / Gap
Context engineering (trimming or summarizing history) edits the trajectory prefix, invalidating later KV states and forcing re-prefill, so harnesses defer reductions to a threshold and keep only a few recent rounds, trading re-prefill cost against task accuracy. KV cache reads take 82.4% of total API cost (Figure 13), and standard prefix caching cannot represent cache states that depend on operation history.

## Method
Cache engineering gives agents two cache operations besides append: drop excludes selected KV entries from future attention, and repos adjusts the position encodings of retained keys, leaving the text trajectory unchanged. The AKV serving engine (built on SGLang) exposes a stateless interface compatible with existing APIs while managing stateful reuse internally with an extended radix tree (drop nodes, drop-aware eviction) and segment-batch attention that restores missing states in a single prefill pass. A tool-response rolling-drop policy and agent-driven recursive self-improvement (RSI) of cache policies are the studied strategies.

## Key Results
- Tool-response rolling-drop vs threshold-triggered summarization (Standard; Text Engineering) across MiniMax-M2.7, GPT-OSS-120B, MiroThinker-1.7-Mini and four benchmarks (BCP, xbench-DS, GAIA-Text, SWE-Verified): average benchmark score +1.7 points; average cost -27.7% vs Standard and -21.9% vs Text Engineering.
- AKV serving: up to 1.2x output throughput and 1.5x P95 request latency speedup (1.18x and 1.51x in the intro).
- Recursive self-improvement of cache policies further reduces cost by 7.1% over expert design (7.1% on held-out tasks per the intro).

## Assumptions
- Agent harness or LLM can issue cache operations and keep the text trajectory, so position-shifted (repos) retained keys remain usable by the model.
- Experiments on SGLang with eight NVIDIA A800-80GB GPUs (4 prefill + 4 decode, TP=4), BF16 weights; costs computed from Groq/MiniMax/Qwen3-30B-A3B token rates, with repos tokens charged at the cache-hit rate.
- Long-horizon deep-research and software-engineering tasks with tool-response-dominated trajectories.

## Limitations / Failure Modes
- Paper states that further exploration of cache engineering strategies, training agents under this scheme, and serving support for linear attention models remain future work.
- When cache management is exposed to the agent as a tool (100-task BCP subset), MiniMax-M2.7's per-task cost rises from 5.4 to 5.9 cents vs Standard because it executes more turns (GPT-OSS-120B falls from 13.4 to 12.1 cents).
- Single-agent, single-trajectory cache control; no cross-session memory or multi-tenant policy (not evaluated).

## Reusable Ingredients
- drop and repos as explicit KV operations, with the formalization that identical token sequences can give different cache states under different operation histories.
- Extended radix tree with drop nodes plus segment-batch attention to restore missing states in one prefill pass.
- Tool-response rolling-drop policy (retain latest 12 tool responses) and an RSI loop to search cache policies.

## Open Questions
- How should drop decisions be learned or trained into the agent rather than set by a rolling heuristic?
- Can dropped spans be demoted to external memory (summary or retrieval) instead of simply excluded from attention?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Shows a context-management action (what the agent still attends to) implemented as a cache operation, collapsing the boundary between context and cache layers. A key reference for the proposed joint framework's operation interface.

## Abstract (original)

> Large Language Model (LLM) agents can handle increasingly complex tasks, navigating long trajectories of observations and actions. As these trajectories grow, key-value (KV) cache I/O and storage become the dominant cost. Trajectories can also exceed the LLM's maximum context length, requiring control over active cache growth. Prior work uses context engineering to reduce cache size by trimming or summarizing history. However, modifying the trajectory prefix invalidates subsequent cached states and triggers costly re-prefilling of retained context. Task accuracy can also suffer when too little context is retained to limit re-prefill costs. We propose cache engineering as a new scheme. It allows agents to directly control their active KV cache without modifying the trajectory or re-prefilling retained context. Specifically, agents can proactively use drop to exclude selected cache from future attention and repos to adjust retained keys' position encodings. We formalize these cache operations and identify history dependence as a serving challenge: identical token sequences can yield different cache states under different cache operation sequences, making prefix matching insufficient for correct cache reuse. Thus, we co-design the AKV serving engine. It provides a stateless interface compatible with existing serving APIs, while internally managing stateful cache reuse, eviction, and restoration. Experiments show that a tool-response rolling-drop cache policy improves average benchmark scores by 1.7 points and reduces average cost by 27.7%, compared with conventional threshold-triggered summarization. With AKV, it achieves up to 1.2x the output throughput and a 1.5x speedup in P95 request latency. Recursive self-improvement of cache policies further reduces cost by 7.1% over expert design. Our code is at https://github.com/thu-nics/AKV.

