---
type: paper
node_id: paper:fan2026_rethinking_cache_eviction
title: "Rethinking KV Cache Eviction for Agentic LLM Serving"
authors: ["Jiakun Fan", "Han Meng", "Yuxuan Xia", "Hao Mark Chen", "Dong Li", "Dimitrios S. Nikolopoulos"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2611.00391"
  doi: null
  s2: null
tags: ["m3-kv", "named-system", "eviction", "suffix-preservation"]
added: 2026-11-27T16:45:10Z
---

# Rethinking KV Cache Eviction for Agentic LLM Serving

## One-line thesis
Penelope (Rethinking KV Cache Eviction for Agentic LLM Serving) keeps the shared prefix, evicts from the head of the remaining history and keeps the cached suffix, recomputing gaps over a GPU-CPU cache; mean TTFT -60% vs SGLang on real agent traces.

## Problem / Gap
Serving engines (vLLM, SGLang) evict KV from the ends of cached sequences to keep prefixes shareable, but under causal attention the tail tokens are the most expensive to recompute, and agent histories exceed 64K tokens in 79% of requests (TraceLab). Evicting from the head leaves gaps that prefix lookup cannot handle and that GPU and CPU tiers can evict inconsistently.

## Method
Penelope keeps the shared prefix and applies LRU-selected head-first eviction to the remaining history, releasing only the leading KV blocks needed. Radix-tree nodes keep token sequences and links with KV marked missing, so later requests match through gaps and reuse the retained suffix. A prefill-only "phantom request" restores the missing historical segment in the same batch as the real request, writing K/V before the real request's attention reads it. GPU and CPU tiers are kept exclusive and managed as one logical cache with a single LRU + head-first eviction order, deciding what to discard before migrating.

## Key Results
- Qwen3-8B on one H100, evicting ~30% of cached tokens from position 2K instead of from the end: request latency speedup 1.14x at 8K context and 2.93x at 128K (cost model predicts these within 4%).
- GPU-only, Claude Code traces vs native SGLang: mean TTFT reduced 36-60% and mean JCT 27-37% across Qwen3-8B/32B/235B; on FreeInference (8B) TTFT -30% / -32% but JCT only about 2% (sessions dominated by tool waits).
- GPU-CPU two-tier vs SGLang offloading (CPU-prefix-aware scheduler baseline): mean TTFT -46-76% and mean JCT -36-60%; hit rate +29-30 points (8B, 32B) and +43 points (235B).

## Assumptions
- Full causal attention in every layer (the recomputation cost model c(i) ~ c_fixed + c_attn(i+1) assumes this); evaluated on Qwen3-8B, Qwen3-32B and Qwen3-235B-A22B-Instruct-2507-FP8.
- Coding-agent traces (Claude Code via Trace Commons: 24 sessions, 4,688 requests; FreeInference) replayed on SGLang (commit c36a10aa) with H100 (A100 for generalization), PCIe Gen4 x16, 64-token KV blocks, GPU capacity deliberately capped to create memory pressure.
- Retained suffix KV stays valid because the model and matching token history are unchanged.

## Limitations / Failure Modes
- Gains shrink when there is no cache pressure (8B with N=2 sessions: 99.5% hit rate, TTFT and JCT differ by less than 3%) or when sessions are dominated by tool waits (JCT improves ~2% on FreeInference).
- Only SGLang with Qwen3 models is evaluated; the Claude Code initial context missing from public traces is reconstructed with synthetic tokens. No other engine or non-full-attention architecture (not evaluated).
- Eviction operates on token-prefix/radix-tree matches only; no semantic or cross-session memory governance (not evaluated).

## Reusable Ingredients
- Position-dependent recomputation cost model C(s,b) ~ b*c_fixed + c_attn*(b*s + b(b+1)/2) to score eviction candidates.
- Keep radix-tree token structure with KV marked "missing" so suffix reuse survives partial eviction.
- Phantom prefill-only request in the same batch to restore gaps, plus a single logical eviction order across exclusive GPU and CPU tiers.

## Open Questions
- Does head-first eviction hold for agents whose context is rewritten, summarized or compacted between turns, which breaks suffix validity?
- How should position-aware eviction combine with semantic importance or memory-level policies rather than LRU alone?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Concrete example of cache-layer eviction specialized to agent workloads, with GPU-CPU tiering; its reliance on unchanged token history is the point where a joint context/memory/cache framework must coordinate with context rewriting.

## Abstract (original)

> Key-value (KV) caches impose substantial memory pressure on large language model serving systems, requiring cache eviction when capacity is insufficient. Existing mechanisms typically evict KV from the ends of cached sequences to preserve prefix sharing across requests. However, agent workloads repeatedly reuse long histories across successive turns. Recomputing the KV cache for tokens near the end of a sequence is substantially more expensive than for earlier tokens because their attention computation involves longer histories. To address this problem, we propose preserving shared prefixes and evicting the KV cache from the beginning of the remaining history while retaining the cached suffix. We build Penelope around this strategy by co-designing the eviction policy, KV recomputation, and unified GPU-CPU cache management. Returning requests reuse the KV cache retained in GPU or CPU memory and recompute only missing segments while preserving reuse of the cached suffix. We implement Penelope in SGLang and evaluate it on three Qwen3 model sizes using real agent traces. Compared with SGLang, Penelope reduces mean time to first token by up to 60% and job completion time by up to 37% with a GPU-only cache, and by up to 76% and 60% with a two-tier GPU-CPU cache.

