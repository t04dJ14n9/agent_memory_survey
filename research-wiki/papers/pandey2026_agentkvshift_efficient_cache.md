---
type: paper
node_id: paper:pandey2026_agentkvshift_efficient_cache
title: "AgentKVShift: Efficient KV Cache Reuse for Agentic Memory Systems"
authors: ["Nilesh Prasad Pandey", "Jason Kong", "Lanxiang Hu", "Quanling Zhao", "Yujie Zhao", "Onat Gungor", "Hao Zhang", "Tajana Rosing"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2607.21604"
  doi: null
  s2: null
tags: ["m3-kv", "m2-memory", "named-system", "non-prefix-reuse", "cross-cutting"]
added: 2026-11-27T16:45:18Z
---

# AgentKVShift: Efficient KV Cache Reuse for Agentic Memory Systems

## One-line thesis
AgentKVShift reuses KV of retrieved agentic-memory units with a probe-estimated memory-level residual correction applied to all reused tokens, reaching near full-recompute quality at 10-30% refresh.

## Problem / Gap
Every retrieval in an agentic memory system (notes, summaries, keywords, tags) triggers full re-encoding of memory units into KV states, which dominates prefill latency. Prefix caching does not apply to varying retrieval order, and selective-recompute methods (CacheBlend, ProphetKV) designed for RAG passages degrade substantially on structured agentic memories.

## Method
AgentKVShift is a training-free, per-memory-unit correction. It recomputes fresh KV for a small probe set of tokens (top-b by layer-1 divergence, b = ceil(r*n)), estimates a shared memory-level offset of the K and V reuse residual at every layer, and applies it as a single weighted vector addition to all non-probe reused tokens. This rests on a spectral finding that the residual decomposes into a shared chunk-level offset plus small token-wise fluctuations, so the refresh budget also corrects the tokens it does not recompute.

## Key Results
- LoCoMo, r=0.1, AMem with Qwen2.5-3B-Instruct: F1 0.319 vs Full Recompute 0.339 (5.9% relative drop), while CacheBlend and ProphetKV drop by 47.5% and 63.1%; relative drop stays within 1.5-6% across configurations.
- AMA-Bench-Recall, Qwen3-32B with AMem, r=0.3: weighted-average F1 0.284 vs Full Recompute 0.296; within 3% LLM-judge accuracy of full recompute.
- Prefill speedups of 2-3.5x over no-KV-reuse on a single A100 GPU; under 2- and 4-bit KV quantization retains over 2x the F1 of prior reuse methods.

## Assumptions
- Memory units are retrieved as fixed chunks (note-based AMem, graph-based LiCoMemory) and a cached KV exists per chunk; four open models, Qwen2.5-3B, Qwen3-4B, Mistral-7B, Qwen3-32B.
- Theoretical bound assumes sub-Gaussian token-wise fluctuations and that memory-level bias dominates probe estimation error.
- Single GPU (A100; H200 for Qwen3-32B AMA-Bench and throughput profiling).

## Limitations / Failure Modes
- Sub-Gaussian assumption fits keys more cleanly than values, especially in shallow layers (paper admits asymmetric K/V or layer-dependent probe budgets are left to future work).
- All KV-reuse methods, including AgentKVShift, leave a wider gap on cross-chunk reasoning (Causal Inference, State Updating) because correction is memory-local; state-aware reuse is future work.
- Evaluated only on QA benchmarks (LoCoMo, AMA-Bench) with single-GPU serving; no multi-turn agent trajectories, memory updates or cache eviction (not evaluated).

## Reusable Ingredients
- Probe-based residual estimation: recompute a small probe set and mean-shift the remaining cached K/V of a chunk.
- Per-memory spectral (SVD of residual, mean-centered) diagnostic to decide whether a reuse method leaves a shared offset uncorrected.
- Composes with KV quantization (KIVI, OTT) since the probe estimate absorbs average quantization error.

## Open Questions
- Can the memory-level offset be maintained across memory updates (re-summarization, tag changes) instead of being re-estimated per retrieval?
- How would state-aware correction conditioned on the agent's reasoning state close the cross-chunk reasoning gap?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Direct bridge between agent memory (retrieved structured memory units) and KV-cache reuse, a non-prefix reuse path. Shows memory representation choices change the achievable cache reuse, which a joint context/memory/cache framework should exploit.

## Abstract (original)

> Memory-augmented LLM agents maintain context across hundreds of interactions through agentic memory systems that actively curate retrieved content with LLM-generated metadata such as summaries, keywords, and tags. From an inference cost standpoint, every retrieval triggers a full re-encoding of these structured memory units into Key-Value (KV) states, which dominates prefill latency. Existing training-free KV reuse methods mitigate this by selectively recomputing a small fraction of tokens, but were designed for RAG-style raw passages and degrade on structured agentic memories. We present AgentKVShift, a training-free, probe-guided KV residual correction method that operates per retrieved memory unit. One of the crucial insights we demonstrate is that the per-memory KV reuse residual decomposes into a shared memory-level offset plus small token-wise fluctuations. Estimating this offset from a small probe set allows us to correct every reused token by a single weighted correction. Unlike prior reuse methods which decide which tokens to recompute and leave the rest of the cache stale, AgentKVShift also corrects the tokens it does not recompute, turning the refresh budget into useful signal across the entire chunk. Across four open-source LLMs spanning 3B to 32B parameters and two long-horizon agentic memory benchmarks (long-term dialogue and agentic applications), AgentKVShift achieves near full recompute performance while refreshing only 10-30% of the cache, outperforming baselines at the same recompute ratio. It requires up to 5x lower recompute to reach this near-full performance, which prior reuse methods only attain at 45-55% refresh. In this regime, AgentKVShift delivers prefill speedups of 2-3.5x over no-KV-reuse on a single A100. AgentKVShift orthogonally composes with KV cache quantization, retaining over 2x the F1 of prior reuse methods under aggressive 2- and 4-bit settings.

