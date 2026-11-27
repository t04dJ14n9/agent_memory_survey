---
type: paper
node_id: paper:fu2026_capture_lifecycle_cache
title: "Capture the lifecycle: KV Cache management in ReAct Agents with KVTether"
authors: ["Kaihua Fu", "Yukun Zhou", "Chaokun Chang", "Yinghao Yu", "Luping Wang", "Guodong Yang", "Jiuchen Shi", "Quan Chen", "Wei Wang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2609.39819"
  doi: null
  s2: null
tags: ["m3-kv", "named-system", "lifecycle", "harness-semantics"]
added: 2026-11-27T16:45:14Z
---

# Capture the lifecycle: KV Cache management in ReAct Agents with KVTether

## One-line thesis
KVTether traces harness semantic primitives to give each message's KV a lifecycle state (Active, Suspended, Discarded), reclaiming discarded KV first and protecting suspended KV awaiting reuse; latency up to 26.3% lower vs LMCache and 17.4% vs MORI.

## Problem / Gap
The KV storage layer sees only pages, prefixes and access events, so it cannot tell logically dead KV from live KV or waiting-for-tool KV from cold KV; zombie KV occupies up to 36.3% of LMCache capacity and 71.0-95.0% of LRU evictions are wrong-direction across three workloads. Workflow-structure-based importance inference does not fit ReAct agents, whose topology emerges at runtime.

## Method
KVTether has three modules: a semantic primitive model (message-level primitives used inside existing harness context-management code, exporting lifecycle events), an event-driven lifecycle manager that maps message events to KV lifecycle states (Active, Suspended, Discarded) and aggregates retention demands across contexts, and a state-guided KV cache engine over GPU HBM, host memory and remote memory. The engine bypasses or reclaims Discarded KV first, then applies MRU within the live-idle (Suspended) tier, since newly suspended KV is usually needed later than older live KV, without per-entry reuse prediction.

## Key Results
- GLM-4.7 (358B) on SGLang with 12 GB200 GPUs, Agent-X, Agent-G and Codex workloads at 5 RPS settings each: end-to-end latency reduced by up to 26.3% vs LMCache and 17.4% vs MORI (16.5% and 12.4% on average); prefill time -29.2% / -23.3% on average.
- Estimated task pricing lowered by 40.0% vs LMCache and 33.2% vs MORI on average; KV hit ratio gains of 33.3% and 24.5% on average.
- Integration into six agent harnesses took 26-216 lines of code per harness; per-LLM-call overhead is estimated at 2.0% of call duration for 256K-token inputs.

## Assumptions
- ReAct-style coding agents (Codex, Hermes, SWE-agent, Agent-X, Agent-G) whose context manager keeps ordered message lists; developers can instrument it with primitives (append, replace, remove, fork, one-shot).
- GLM-4.7 (358B) with prefill-decode disaggregation (1 prefill + 2 decode, TP=4), SGLang 0.5.8, LMCache 0.5.5, MoonCake 0.3.8, 400 GB KV pool per node; pricing estimated with DeepSeek-V4-Pro rates.
- Relative order of cache events (suspended KV reuse trend) is preserved so that MRU stays useful; precise reuse intervals are not assumed.

## Limitations / Failure Modes
- Requires harness-side integration (primitive calls in context-management code) and replicating the inference engine's tokenization to map messages to KV ranges (about 350 ms for a 256K-token input).
- Task pricing is estimated from token rates, not measured on a billed service; evaluation uses one model (GLM-4.7) and one serving stack (SGLang) (other models/engines not evaluated).
- Cache-only scope: no memory-level (cross-session) or context-content decisions such as what to summarize (not evaluated).

## Reusable Ingredients
- Message-level lifecycle primitives (append, replace, remove, fork, one-shot) as a harness-to-serving semantic interface.
- Three-state KV lifecycle (Active / Suspended / Discarded) with dead-KV-first reclamation, then MRU among suspended KV.
- Zombie-KV share and wrong-direction eviction ratio as diagnostic metrics for cache policies.

## Open Questions
- Can the same lifecycle events also drive context compaction and memory write/forget decisions, not only KV eviction?
- Does MRU among suspended KV hold when tool latencies are heavy-tailed or when queueing changes the reuse order?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Closest existing example of a harness-to-cache semantic interface: context operations (replace, fork, compaction) define KV lifecycle. Supports the survey's argument that a joint context/memory/cache framework needs shared lifecycle semantics, but it covers cache only.

## Abstract (original)

> Efficient serving of long-context reasoning-and-acting (ReAct) agents relies on KV cache reuse to reduce large language model (LLM) prefill latency and monetary cost. However, a semantic gap exists between agent harnesses and the underlying serving stack. Through context mutation, tool execution, and subagent coordination, context messages may become actively engaged, permanently discarded, and temporarily unused, while the serving stack only observes accesses to the corresponding KV cache. This lifecycle blindness prevents recency-only policies such as LRU from reclaiming dead KV promptly and from preserving older KV that will be reused sooner than newer entries. We present KVTether, a lifecycle-aware KV cache management framework for ReAct agents. By tracing semantic primitives embedded in agent harnesses, KVTether captures runtime lifecycle semantics during highly dynamic execution. KVTether then translates message-level semantics into KV-level lifecycle states and uses these states to drive state-prioritized cache management without exposing physical complexities to agent harnesses. After reclaiming dead KV, KVTether preferentially preserves live-but-idle KV that is waiting for reuse, reducing premature eviction before reuse. Across agent benchmarks and production workloads, KVTether reduces end-to-end request latency by up to 26.3% and 17.4% relative to LMCache and MORI, respectively, and lowers estimated task cost by 40.0% and 33.2% on average.

