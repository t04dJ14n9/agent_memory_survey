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
## Open Gaps
# Gap Map

_Field gaps with stable IDs. Mirrors SURVEY.md §6 (2026-11-28). "Closest work" papers are linked by `addresses_gap` edges in `graph/edges.jsonl` (partial coverage only)._

| ID | Gap | Status |
|---|---|---|
| G1 | Unified object model across context, memory and KV (one ID/dependency graph spanning harness objects, memory records and KV pages) | unresolved |
| G2 | Shared cross-layer lifecycle with propagation of dead/suspended/consolidated/deleted states | unresolved |
| G3 | Cross-layer consistency and deletion guarantees (rollback/forget complete only when transcript, memory and KV agree; audited) | unresolved |
| G4 | Memory-tier-aware, position-independent KV residency with staleness tracking inside a shared serving engine | unresolved |
| G5 | Edit-as-cache-operation covering both context edits and memory updates, with history-aware reuse matching | partially addressed (context side only) |
| G6 | Semantic, plan-aware "future-use" retention signal shared by context, memory and KV policies | partially addressed (per layer) |
| G7 | Cache-aware context and memory policies that optimize measured TTFT/JCT and hit ratio rather than tokens | partially addressed (context 
## Key Papers (183 total)
- [paper:abhyankar2024_infercept_efficient_intercept] InferCept: Efficient Intercept Support for Augmented Large Language Model Inference: InferCept keeps context state across tool/environment interceptions instead of discarding and recomputing it (recompute was 37-40% of forwarding time)
- [paper:annapureddy2026_epistemics_agent_memory] The Epistemics of Agent Memory: Measuring, and Governing, the Consolidation Decision in Long-Horizon LLM Agents: Studies the consolidation decision (keep, compress, abstract, forget) in long-horizon agents with learned boundaries, ConsolidationBench and governed 
- [paper:arif2026_intentaware_caching_efficient] Intent-Aware Caching for Efficient LLM Serving
- [paper:arslan2026_nexus_depthadaptive_kvcache] Nexus: Depth-Adaptive KV-Cache Splicing and Retrieval-Decoupled Tool Routing for Agentic LLMs on Unified Memory
- [paper:asif2026_lcguard_latent_communication] LCGuard: Latent Communication Guard for Safe KV Sharing in Multi-Agent Systems
- [paper:bamidele2026_amvl_lifecyclemanaged_agent] AMV-L: Lifecycle-Managed Agent Memory for Tail-Latency Control in Long-Running LLM Systems: AMV-L manages agent memory items with utility-scored lifecycle tiers and bounded tier-aware retrieval, cutting p99 latency 4.4x and raising throughput
- [paper:bian2025_tokencake_kvcachecentric_serving] TokenCake: A KV-Cache-centric Serving Framework for LLM-based Multi-Agent Applications: TokenCake offloads idle agents' KV during function calls with predictive upload and partitions GPU KV memory by agent-graph and runtime priority, cutt
- [paper:bian2026_tokendance_scaling_multiagent] TokenDance: Scaling Multi-Agent LLM Serving via Collective KV Cache Sharing: TokenDance shares KV collectively across multi-agent All-Gather rounds and stores sibling caches as b
## Recent Relationships (17 total)
  paper:fu2026_capture_lifecycle_cache --addresses_gap--> gap:G1
  paper:chun2026_hemer_heterogeneous_memory --addresses_gap--> gap:G1
  paper:li2025_memos_memory_system --addresses_gap--> gap:G2
  paper:zhao2026_can_agent_harnesses --addresses_gap--> gap:G2
  paper:zhang2026_aborted_but_not --addresses_gap--> gap:G3
  paper:wang2026_memory_cache_exact --addresses_gap--> gap:G3
  paper:pandey2026_agentkvshift_efficient_cache --addresses_gap--> gap:G4
  paper:fu2026_cache_engineering_agents --addresses_gap--> gap:G5
  paper:ma2026_leyline_cache_directives --addresses_gap--> gap:G5
  paper:chatterjee2026_pace_keeping_right --addresses_gap--> gap:G6
  paper:su2026_refold_trainingfree_reversible --addresses_gap--> gap:G7
  paper:hong2026_contexture_runtime_context --addresses_gap--> gap:G7
  paper:li2025_continuum_efficient_robust --addresses_gap--> gap:G8
  paper:ye2025_kvcomm_online_crossc
