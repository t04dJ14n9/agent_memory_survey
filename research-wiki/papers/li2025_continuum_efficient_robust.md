---
type: paper
node_id: paper:li2025_continuum_efficient_robust
title: "Continuum: Efficient and Robust Multi-Turn LLM Agent Scheduling with KV Cache Time-to-Live"
authors: ["Hanchen Li", "Runyuan He", "Qiuyang Mang", "Qizheng Zhang", "Huanzhi Mao", "Xiaokun Chen", "Hangrui Zhou", "Huanchen Zhang", "Alvin Cheung", "Joseph Gonzalez", "Ion Stoica"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2511.02230"
  doi: null
  s2: null
tags: ["m3-kv", "tool-call", "retention", "ttl"]
added: 2026-11-27T16:45:25Z
---

# Continuum: Efficient and Robust Multi-Turn LLM Agent Scheduling with KV Cache Time-to-Live

## One-line thesis
Continuum pins a tool-calling request's KV in GPU memory for a time-to-live set from reload cost and eviction-induced queueing, with program-level FCFS; >8x better average job completion time on SWE-Bench, BFCL, OpenHands.

## Problem / Gap
Engines apply end-of-turn eviction, discarding a finished request's KV when others are waiting, which forces re-prefill or reload after each tool call and adds per-turn queueing delay that accumulates over turns even with CPU offloading. Prior work (InferCept) decides on reload cost alone, and Autellix, Ayo, Alto and Parrot do not retain KV or assume static workflows; tool-call durations are also only partly predictable.

## Method
For each request that emits a tool call, Continuum pins its KV in GPU memory with a time-to-live chosen to maximize the expected benefit (prefill/reload cost saved plus reduced queueing delay, weighted by the probability the tool returns within the TTL, estimated from an empirical CDF of historical per-tool durations) minus the cost of occupying GPU memory. When the TTL expires the KV is evicted automatically, bounding damage from mispredicted durations; a fixed default TTL covers cold start. It is combined with program-level first-come-first-serve scheduling, implemented on vLLM via a tool-call handler.

## Key Results
- Across three hardware/model setups (Llama-3.1 8B/70B, Gemma-3 12B; A100, H100, B200) on SWE-Bench, BFCL and OpenHands workloads vs vanilla vLLM and Autellix (also with LMCache CPU offloading): delay reduced 1.12x to 3.66x, throughput improved 1.10x to 3.22x.
- Real SWE-agent, 500 SWE-Bench-Verified tasks on Company A's internal H100 testbed: delay reduced by up to 8.18x with a higher pass rate than baselines (baseline runs exceeding 15 minutes are preempted and counted as failures).
- Abstract: average job completion time improved by over 8x with Llama-3.1 8B/70B, Gemma-3 12B and GLM-4.5 355B.

## Assumptions
- ReAct-style agents with a sequential reason-tool-reason rhythm (parallel tool calls also fit); tool name is identifiable and per-tool durations have a usable historical distribution.
- Implemented on vLLM 0.10.2, with LMCache 0.3.7 for CPU DRAM offloading (100 GB on A100; 200 GB per GPU on B200 and H100); synthetic Poisson arrivals of agent programs.
- Pinned KV is kept in GPU memory; retention is judged per request, within one engine and session-aware routing.

## Limitations / Failure Modes
- Paper states design is optimized for ReAct-style tool-interleaving agents; non-linear control flows (speculative branches, asynchronous multi-agent coordination, context folding) may violate the sequential flow and need future changes.
- Gains depend on tool-duration predictability only through the TTL; a mispredicted long tool call wastes the held GPU memory until the TTL expires.
- Retention is by time only: no content-aware or semantic value of KV, and no cross-session reuse (not evaluated).

## Reusable Ingredients
- TTL-based KV pinning with argmax over tau of P(tau, f) x (T*eta + Prefill-Reload) - tau, using per-tool empirical duration CDFs and a cold-start fallback hierarchy (per-tool, global, fixed default).
- Program-level FCFS to preserve multi-turn continuity and avoid per-turn queueing delay.
- Modular tool-call handler hooked at request entry/exit of the engine.

## Open Questions
- How should TTL retention be extended to non-sequential agent flows such as multi-agent coordination and context folding?
- Can TTL be set from context-level semantics (e.g., whether the next turn will actually reuse the pinned prefix) rather than tool duration alone?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Canonical example of agent-aware KV retention (pin through tool calls) that treats scheduling and cache as one problem. Establishes the baseline a joint framework must beat, and its tool-duration signal could be one input to a shared context/memory/cache policy.

## Abstract (original)

> KV cache management is essential for efficient LLM inference. To maximize utilization, existing inference engines evict finished requests' KV cache if new requests are waiting. This policy breaks for agentic workloads, which interleave LLM calls with tools, introducing pauses that prevent effective KV reuse across turns. Since many tool calls have much shorter durations than human response multi-turn chatbot, it would be promising to retain the KV cache in during these tools. However, many challenges remain. First, we need to consider both the potential cost of recomputation or reloading (if offloading enabled) as well as the increasing queueing delays after eviction from GPU. Second, due to the internal variance of tool call durations, the method needs to remain robust under limited predictability of tool call durations. We present Continnum, a serving system to optimize job completion time for multi-turn agent workloads by introducing time-to-live mechanism for KV cache retention. For requests that generate tool calls, Continnum selectively pins the KV cache in GPU memory with a time-to-live value determined by the reload cost and potential queueing delay induced by eviction. When the TTL expires, the KV cache can be automatically evicted to free up GPU memory, providing robust performance under edge cases. When combined with program-level first-come-first-serve, Continnum preserves multi-turn continuity, and reduces delay for agentic workflows. Evaluations on real-world agents (SWE-Bench, BFCL, OpenHand) with Llama-3.1 8B/70B, Gemma-3 12B, and GLM-4.5 355B shows that Continnum improves the average job completion times by over 8x while improving throughput.

