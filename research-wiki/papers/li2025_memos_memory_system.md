---
type: paper
node_id: paper:li2025_memos_memory_system
title: "MemOS: A Memory OS for AI System"
authors: ["Zhiyu Li", "Chenyang Xi", "Chunyu Li", "Ding Chen", "Boyu Chen", "Shichao Song", "Simin Niu", "Hanyu Wang", "Jiawei Yang", "Chen Tang", "Qingchen Yu", "Jihao Zhao", "Yezhaohui Wang", "Peng Liu", "Zehao Lin", "Pengyuan Wang", "Jiahao Huo", "Tianyi Chen", "Kai Chen", "Kehang Li", "Zhen Tao", "Huayi Lai", "Hao Wu", "Bo Tang", "Zhengren Wang", "Zhaoxin Fan", "Ningyu Zhang", "Linfeng Zhang", "Junchi Yan", "Mingchuan Yang", "Tong Xu", "Wei Xu", "Huajun Chen", "Haofen Wang", "Hongkang Yang", "Wentao Zhang", "Zhi-Qin John Xu", "Siheng Chen", "Feiyu Xiong"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2507.03724"
  doi: null
  s2: null
tags: ["m2-memory", "m3-kv", "memory-os", "cross-cutting", "activation-memory"]
added: 2026-11-27T16:36:22Z
---

# MemOS: A Memory OS for AI System

## One-line thesis
MemOS unifies plaintext, activation (KV-cache) and parameter memory as MemCubes with provenance and lifecycle metadata, and a scheduler that migrates memory between types, e.g. promoting hot plaintext to KV.

## Problem / Gap
LLMs lack a well-defined memory management system: parametric memory is costly to update, and RAG is a stateless "on-the-fly retrieval and transient composition" pipeline without lifecycle tracking, versioning or permission-aware scheduling. Memory is not treated as a schedulable, evolvable system resource across types.

## Method
MemOS models memory as three types (plaintext, activation/KV-cache, parameter) wrapped in a MemCube, whose metadata holds descriptive identifiers (timestamp, origin signature, semantic type), governance attributes and behavioral usage indicators. MemScheduler picks the best-fit memory type per task semantics, window size and resource constraints, promotes frequently recalled plaintext to Activation Memory (KV cache), distills stable templates into Parameter Memory, and demotes underused KV entries to plaintext or cold storage. MemLifecycle runs each memory as a state machine (Generated, Activated, Merged, Archived) with a "Time Machine" snapshot/rollback, and MemGovernance enforces access control and audit.

## Key Results
- LoCoMo, all methods on GPT-4o-mini, single 80GB H800: MemOS-1031 overall LLM-judge 75.80 vs Memobase 72.01, Mem0 64.57, Zep 59.22; context tokens 1589 (Mem0 1172, Memobase 2102); overall F1 45.27 vs Memobase 50.18 (Memobase also higher on temporal reasoning, 81.20 vs 75.18).
- KV-injection vs prompt-injection of preprocessed memory (HuggingFace transformers, single H800): Qwen2.5-72B achieves a 91.4% TTFT reduction under long-context, short-query conditions; output sequences identical under both methods.
- Table 7 (add/search API under QPS pressure): MemOS-1031 reaches a 100% success rate and reasonable latency even under 100 QPS.

## Assumptions
- KV evaluation assumes memory is already preprocessed and cached on GPU in KV format, avoiding repeated prompt encoding; the "Build" time is reported separately.
- Memory-augmented baselines (MIRIX, Mem0, Zep, Memobase, Supermemory, MemU) are compared on the same GPT-4o-mini backbone with best-validation configs; MIRIX token consumption is omitted "due to system limitations".
- End-to-end benchmarks are LoCoMo, LongMemEval, PreFEval and PersonaMem, all run on an 80GB H800 GPU under identical hardware and software configurations.

## Limitations / Failure Modes
- The KV (activation memory) path is measured only with HuggingFace transformers on one GPU, not inside a multi-tenant serving engine with prefix caching or eviction (not evaluated).
- No experiment covers cross-type migration (plaintext to KV to parameter), parameter-memory distillation, Time Machine rollback, or KV staleness after a memory update (not evaluated); these are described in the design and application sections only.
- Memobase beats MemOS-1031 on overall F1 (50.18 vs 45.27) on LoCoMo.

## Reusable Ingredients
- MemCube metadata schema (origin signature, version, governance and usage attributes) as a unit shared by text, KV and parameter memory.
- MemScheduler promotion/demotion rule: stable, frequently accessed plaintext becomes KV activation memory; underused KV is demoted to plain memory and archived.
- MemLifecycle states (Generated, Activated, Merged, Archived, plus Frozen) with snapshot rollback.

## Open Questions
- How should a scheduler decide when promoting plaintext to KV pays off once KV is stored in a shared serving engine with eviction pressure?
- What invalidates an activation-memory MemCube when its source plaintext is updated, merged or rolled back?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Closest prior art to a framework that jointly governs context, memory and cache: MemCube and MemScheduler already unify plaintext, KV and parameter memory with lifecycle metadata. It leaves the serving-engine KV consistency, eviction and rollback questions untreated, which marks the gap for the survey's gap table.

## Abstract (original)

> Large Language Models (LLMs) have become an essential infrastructure for Artificial General Intelligence (AGI), yet their lack of well-defined memory management systems hinders the development of long-context reasoning, continual personalization, and knowledge consistency.Existing models mainly rely on static parameters and short-lived contextual states, limiting their ability to track user preferences or update knowledge over extended periods.While Retrieval-Augmented Generation (RAG) introduces external knowledge in plain text, it remains a stateless workaround without lifecycle control or integration with persistent representations.Recent work has modeled the training and inference cost of LLMs from a memory hierarchy perspective, showing that introducing an explicit memory layer between parameter memory and external retrieval can substantially reduce these costs by externalizing specific knowledge. Beyond computational efficiency, LLMs face broader challenges arising from how information is distributed over time and context, requiring systems capable of managing heterogeneous knowledge spanning different temporal scales and sources. To address this challenge, we propose MemOS, a memory operating system that treats memory as a manageable system resource. It unifies the representation, scheduling, and evolution of plaintext, activation-based, and parameter-level memories, enabling cost-efficient storage and retrieval. As the basic unit, a MemCube encapsulates both memory content and metadata such as provenance and versioning. MemCubes can be composed, migrated, and fused over time, enabling flexible transitions between memory types and bridging retrieval with parameter-based learning. MemOS establishes a memory-centric system framework that brings controllability, plasticity, and evolvability to LLMs, laying the foundation for continual learning and personalized modeling.

