---
type: paper
node_id: paper:zhou2026_are_ready_agentnative
title: "Are We Ready For An Agent-Native Memory System?"
authors: ["Wei Zhou", "Xuanhe Zhou", "Shaokun Han", "Hongming Xu", "Guoliang Li", "Zhiyu Li", "Feiyu Xiong", "Fan Wu"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2606.24775"
  doi: null
  s2: null
tags: ["m2-memory", "benchmark", "data-management"]
added: 2026-11-27T16:36:48Z
---

# Are We Ready For An Agent-Native Memory System?

## One-line thesis
A data-management study decomposes agent memory into storage, extraction, retrieval/routing and maintenance, evaluates 12 systems on 11 datasets, and finds no architecture dominates.

## Problem / Gap
Existing agent-memory evaluations rely on end-to-end task metrics (e.g., F1, BLEU) and treat memory as a monolithic black box, leaving operational cost, per-module trade-offs and robustness under dynamic knowledge updates insufficiently explored. Prior work also omits many representative architectures and limits scope to a few chatbot-centric datasets.

## Method
The paper decomposes agent memory into four modules: representation and storage, extraction, retrieval and routing, and maintenance, with a taxonomy for each. It evaluates 12 representative memory systems and two reference baselines (Long Context and Embedding RAG) on a unified testbed across five benchmark workloads spanning 11 datasets, along five research questions (task effectiveness, retrieval fidelity, dynamic update robustness, long-horizon stability, operational cost). Fine-grained ablations then build controlled variants that modify one module at a time.

## Key Results
- No single memory system dominates all workloads, but methods that preserve task-critical evidence through structure-guided filtering remain the most competitive overall.
- Highly structured systems incur orders-of-magnitude higher index construction time and query latency than lightweight stores, yet do not consistently deliver proportional accuracy gains.
- For time-dependent queries, raw long-context retrieval still outperforms most memory-backed approaches, indicating that standard semantic consolidation often destroys crucial chronological cues.

## Assumptions
- Agent memory is studied as a standalone data management system, decoupled from the LLM's parametric weights and volatile context windows, focusing on memory-centric systems rather than task-specific agent frameworks.
- Memory quality is measured through QA and task benchmarks (e.g., LoCoMo, LongMemEval, DB-Bench, LongBench) with metrics such as Exact Match, F1 and LLM-judge accuracy.
- Modules can be assessed in isolation by controlled variants that change one module at a time.

## Limitations / Failure Modes
- KV-cache reuse, serving-engine behavior and context-assembly cost at the inference engine are not measured (not evaluated); KV caches appear only as a runtime-state label in the taxonomy and Figure 1.
- The operational-cost study (RQ5) covers 8 of the 12 evaluated systems.
- The text contains no dedicated limitations section, and the "promising directions" promised in the abstract and conclusion are not developed in a separate section (not evaluated).

## Reusable Ingredients
- The four-module decomposition and per-module taxonomy as a vocabulary for comparing memory systems.
- One-module-at-a-time controlled variants, with unified time-overhead traces and a Normalized Utility versus latency view, as an evaluation template.
- The operational scaling rule that efficiency is governed by maintenance scope (localized versus global updates) rather than structure alone.

## Open Questions
- Can consolidation keep chronological cues so memory-backed methods beat raw long-context retrieval on time-dependent queries?
- Can richer memory organization be kept without broad recomputation on each write, the condition under which the paper says it helps?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Supplies a module-level cost and quality baseline for the memory side of the survey, including the finding that localized maintenance is the cost-efficient regime. It does not cover context management or KV-cache reuse, so it leaves open how memory maintenance would be governed jointly with those.

## Abstract (original)

> Memory for large language model (LLM) agents has rapidly evolved from simple retrieval-augmented mechanisms into a data management system that supports persistent information storage, retrieval, update, consolidation, and dynamic lifecycle governance throughout agent execution. Despite this evolution, existing evaluations still benchmark agent memory mainly through end-to-end task success metrics (e.g., F1, BLEU), while treating the underlying system as a monolithic black box. As a result, critical system-level concerns, including operational costs, architectural trade-offs across memory modules, and robustness under dynamic knowledge updates, remain insufficiently explored. In this paper, we present a systematic experimental study of agent memory from a data management perspective. We propose an analytical framework that decomposes agent memory into four core modules: memory representation and storage, extraction, retrieval and routing, and maintenance. Under this framework, we evaluate 12 representative memory systems and two reference baselines across five benchmark workloads spanning 11 datasets. Our extensive end-to-end evaluation shows that no single architecture dominates across all scenarios; instead, effectiveness depends heavily on how well the memory structure aligns with the workload bottleneck. Furthermore, through fine-grained ablation studies, we quantify their individual effects on representation fidelity, retrieval precision, update correctness, and long-horizon stability. Finally, we reveal cost-performance trade-offs under realistic workloads, showing localized maintenance is more cost-efficient than global reorganization. Based on these findings, we identify promising directions towards building truly agent-native memory systems. The code is publicly available at https://github.com/OpenDataBox/MemoryData.

