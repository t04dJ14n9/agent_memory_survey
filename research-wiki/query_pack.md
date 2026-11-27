# Research Wiki Query Pack

_Auto-generated. Do not edit._

## Project Direction
**Problem**

Survey 2023–2026 research on large-model Agents along three coupled directions: Agent context management, Agent memory management, and KV-cache reuse in inference engines for Agent workloads. The survey's only purpose is to find the technical bottlenecks, gaps and paradigm limits that a new framework jointly governing Agent context, memory and cache could address. The full task, as given by the user on 2026-11-27, is below under "Full task".

**Constraints**

- Only original research from 2023–2026: top conferences, top journals, or arXiv.
- Agent scenarios only: multi-turn autonomous tasks, chained tool calls, long-horizon reasoning, cross-session iteration, dynamic memory updates. Ordinary dialogue, RAG and single-pass generation are out of scope except as contrast.
- Documents only; no experiments.
- Every claim cites a paper that was actually located and read (arXiv id, DOI or venue URL). Named systems the brief lists (Penelope, KVTether, AgentKVShift, Cache Engineering) must be found and verified; if one cannot be found, say so in the survey instead of describing it.

**Direction**

1. A complete, coherent survey document covering the three modules, each organized by the same five dimensions: development trajectory, method taxonomy, representative work in detail, advantages and disadvantages, existing bottlenecks.
2. A cross-cutting analysis of how context, memory and KV cache couple, and the evidence that no integrated end-to-end paradigm governs all three.
3. A pain-point list and a summary table of technical gaps.
4. The innovation entry points for the new framework: architecture, memory paradigm, cache-reuse mechanism.

**Background**

The workspace already has related tracks whose summarized papers can seed the survey: `native_memory` (per-user parametric memory, forgetting and audited deletion), `engram_serving` (prefix caching with token-addressed memory dependencies), `deepinfer_research` (prefix caching for hybrid and sliding-window models) and `memory_design` (where conditional memory enters a model). Their `research-wiki/papers/` pages and `literature/pdfs/` are readable from here.

**Non-goals**

- General LLM inference or static-generation KV-cache work with no Agent angle.
- Generic context or caching techniques from before 2023.
- Implementing or benchmarking the new framework.
## Key Papers (54 total)
- [paper:annapureddy2026_epistemics_agent_memory] The Epistemics of Agent Memory: Measuring, and Governing, the Consolidation Decision in Long-Horizon LLM Agents: Studies the consolidation decision (keep, compress, abstract, forget) in long-horizon agents with learned boundaries, ConsolidationBench and governed 
- [paper:bamidele2026_amvl_lifecyclemanaged_agent] AMV-L: Lifecycle-Managed Agent Memory for Tail-Latency Control in Long-Running LLM Systems: AMV-L manages agent memory items with utility-scored lifecycle tiers and bounded tier-aware retrieval, cutting p99 latency 4.4x and raising throughput
- [paper:chhikara2025_mem0_building_productionready] Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory: Mem0 extracts candidate facts and applies LLM-chosen ADD/UPDATE/DELETE/NOOP against similar stored memories (graph variant Mem0g); on LOCOMO it report
- [paper:fang2025_lightmem_lightweight_efficient] LightMem: Lightweight and Efficient Memory-Augmented Generation: LightMem stages memory as sensory filtering, topic-grouped short-term summaries and long-term memory with offline sleep-time consolidation, cutting to
- [paper:fang2025_memp_exploring_agent] Memp: Exploring Agent Procedural Memory: Memp distils trajectories into step-level instructions and script-like procedures with build, retrieve, update and deprecation strategies; procedural 
- [paper:hao2026_selfgc_selfgoverning_context] Self-GC: Self-Governing Context for Long-Horizon LLM Agents: Self-GC treats context as indexed objects (user turns, tool spans, skill state) whose fold/mask/prune lifecycle a side-channel planner proposes and th
- [paper:he2026_inmodel_context_compression] In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents: ASTC uses a hybrid Gated-Delt
