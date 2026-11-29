---
type: paper
node_id: paper:chun2026_hemer_heterogeneous_memory
title: "HeMeR: Heterogeneous Memory Reconciliation for Embodied Agents via Structured KV Reuse"
authors: ["Saehun Chun", "Wonje Choi", "Jinwoo Jang", "Taeyoon Kwack", "Honguk Woo"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2611.16487"
  doi: null
  s2: null
tags: ["cross-cutting", "m-k", "embodied", "memory-kv-reconciliation"]
added: 2026-11-27T16:52:20Z
---

# HeMeR: Heterogeneous Memory Reconciliation for Embodied Agents via Structured KV Reuse

## One-line thesis
HeMeR maps typed memory chunks to KV ranges and recomputes only the KV affected by memory insert, evict, reorder or adapter switch, within a single embodied-agent episode.

## Problem / Gap
Declarative, procedural and working memory are accessed through separate interfaces and composed into one memory context that is processed as a new input at every decision step, forcing full KV recomputation although most contents are unchanged. Prefix caching reuses only stable prefixes, Prompt Cache and CacheBlend depend on segment boundaries, and a procedural LoRA-adapter switch makes KV computed under the previous adapter incompatible even when the other contents are unchanged.

## Method
Each memory content becomes a chunk carrying a persistent ID, memory type, semantic role, dependency annotation, normalized content, token span, KV range and adapter ID. Chunk-Level KV Reconciliation matches chunks across consecutive contexts by persistent ID and schema compatibility (DiffS), then marks INSERT (prefill), EVICT (remove the KV range), REORDER (relocate the KV range), RECOMPUTE (propagated to direct and transitive dependents) or REUSE. A pure position shift is corrected by RoPE key remapping k~ = R(p')R^-1(p)k, restricted to text-side chunks (visual tokens are re-encoded each step); this non-prefix reuse is an approximation. Adapter-Stable KV Reconciliation puts the adapter ID into the KV compatibility condition and recomputes the procedural chunk and its dependents on a switch, relying on LRAgent's shared-attention LoRA (rank 8 on Q and V, shared down-projection) to limit cross-adapter drift. It runs as an inference layer between the agent loop and the backbone, which does storage and retrieval itself.

## Key Results
- Against MemRL (strongest baseline in success), SR / latency per decision step: real-world UR7e (10 trials per method) 83.20% / 1.87 s vs 64.28% / 2.94 s, reuse ratio 72.18%; ALFWorld (Llama-3.2-3B) 71.43% / 0.18 s vs 52.86% / 0.90 s, reuse 75.30%; Habitat (Qwen3-VL-4B) 76.27% / 1.82 s vs 61.80% / 2.68 s, reuse 72.81%.
- ALFWorld replay: 78.3% of processed tokens reused and 7.9% relocated by RoPE remapping, 4,219 tokens (5.6% of the 74,784 Full Rebuild recomputes); cache-processing time 199.4 s to 25.8 s, cache assembly 0.5 s. Per-step profile: local recomputation 267.4 to 39.5 ms, total 1,287.5 to 1,043.3 ms with decoding nearly unchanged (868.9 vs 884.8 ms). TTFT at 50 chunks 73.49 vs 148.59 ms; reuse at invalidation ratio 0.5 is 0.453 vs 0.134-0.184.
- Ablation (ALFWorld SR / reuse): without memory schema 62.67% / 51.39%; without chunk-level reconciliation 59.40% / 42.75%; without adapter-stable reconciliation 64.85% / 66.40% (reuse stays high, success drops).

## Assumptions
- One embodied agent over successive decision steps, with a previous-step cache K_{t-1} (Algorithm 1 prefills from scratch at t = 1 or when none exists); reuse is described only across decision steps of one episode. Whether memory contents or KV persist across tasks is not stated in source; baselines were given the same memory-content pool.
- Developers declare the schema, including dependency annotations; procedural memory is a set of LoRA adapters fine-tuned offline on task-type trajectories (ALFWorld: room-specific plus a shared adapter; real-world dual-section task: one adapter per section).
- Stack and settings: PyTorch 2.5.1, Transformers 4.46.3, PEFT 0.13.2 on 2x RTX A6000 (48GB), bfloat16, greedy decoding, 256 max new tokens, 30 (ALFWorld) / 50 (Habitat) step caps; no shared serving engine is used.

## Limitations / Failure Modes
- Authors' limitation: evaluation covers single-agent tasks; in multi-agent systems, "concurrent updates to shared memory contents may introduce consistency issues between memory contexts and cached KV states", which the framework does not address (concurrency control is future work). The text reports no batched multi-request, paged-KV or shared-engine evaluation, and no deletion semantics beyond removing evicted chunks' KV ranges.
- Approximation: reused KV keeps the influence of its old preceding context. Versus Full Rebuild (5 test contexts): hidden cosine >= 0.984, KL 0.006-0.078 nats, top-1 agreement 0.80 for reordering, eviction and content change; hidden cosine 0.974 after 30 successive updates (naive reuse 0.949). Denser dependencies lower reuse from 85.4% to 61.3% (relative cost 0.247 to 0.368), and 150% / 300% injected distractors drop ALFWorld SR to 53.29% / 15.30%.
- Evidence caveats: the headline 2.94 s to 1.87 s is the real-world setting only (2 tasks x 5 trials per method, goal-conditioned success rate). Baselines (CacheBlend, KEEP as the eviction-only subset of HeMeR's policy, LRAgent) are re-implementations in the authors' harness. The reported per-step latency gaps (0.18 vs 0.90 s ALFWorld; 1.87 vs 2.94 s real-world) are far larger than the TTFT gaps (21.59 vs 22.88 ms; 57.29 vs 83.20 ms), and the paper does not reconcile the two.

## Reusable Ingredients
- A typed chunk schema (persistent ID, type, role, dependencies, adapter ID, token span, KV range) as the diff index between consecutive contexts, with INSERT/EVICT/RECOMPUTE/REORDER/REUSE and dependency propagation.
- RoPE key remapping for pure position shifts, with local recomputation for unsafe cases and text-only restriction in multimodal backbones.
- Adapter ID in the KV compatibility condition, and the evaluation recipe: reuse ratio = 1 - mean(C_t/S_t), hidden-state drift and next-token KL versus Full Rebuild, TTFT versus memory length and invalidation ratio.

## Open Questions
- Can the chunk-to-KV index stay consistent when several agents update shared memory concurrently (versioned chunks, reader-held versions)? The authors leave this open.
- Does reconciliation carry over to a shared, batched serving engine, to KV or memory persisting across tasks, and to deletion, none of which the paper states?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Couples memory updates to KV validity for a single embodied agent: persistent chunk ID to KV range, with insert, evict and reorder handled, i.e. the memory-update side of G5 and a partial G1. It is a research harness on HF Transformers + PEFT (2x A6000) with episode-scoped state, not a shared serving engine, and concurrent multi-agent consistency and cross-task persistence are open, so it is a building block for G4/G5 rather than evidence of engine-level governance.

## Abstract (original)

> Embodied agents make decisions by combining information from heterogeneous memory modules, including declarative memory for explicit knowledge, procedural memory for learned routines, and working memory for current observations. During interaction, the memory contents required for decision making change with the agent's state, goal, and task progress, while many contents remain shared across consecutive decisions. However, existing memory modules are typically accessed through separate interfaces, so each updated memory context is often processed as a new input to the foundation model. This prevents selective key-value (KV) cache reuse for unchanged memory contents and forces full KV cache recomputation even when much of the memory context remains valid. We introduce HeMeR, an inference framework that performs KV reconciliation between dynamically updated memory contexts and reusable KV states. HeMeR tracks declarative, procedural, and working memory contents across action decisions, preserves KV states for unchanged contents, and reconciles only the KV states affected by memory-content updates. This enables efficient and stable inference as memory contents evolve during interaction. We evaluate HeMeR on ALFWorld, Habitat, and real-world robotic deployments requiring coordinated use of heterogeneous memory contents. In the real-world setting, HeMeR achieves 83.20% task success and reduces per-step inference time from 2.94 to 1.87 seconds compared with MemRL, while preserving compatible KV states as task progress updates the memory context.

