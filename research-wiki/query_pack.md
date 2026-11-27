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
## Key Papers (105 total)
- [paper:abhyankar2024_infercept_efficient_intercept] InferCept: Efficient Intercept Support for Augmented Large Language Model Inference: InferCept keeps context state across tool/environment interceptions instead of discarding and recomputing it (recompute was 37-40% of forwarding time)
- [paper:annapureddy2026_epistemics_agent_memory] The Epistemics of Agent Memory: Measuring, and Governing, the Consolidation Decision in Long-Horizon LLM Agents: Studies the consolidation decision (keep, compress, abstract, forget) in long-horizon agents with learned boundaries, ConsolidationBench and governed 
- [paper:bamidele2026_amvl_lifecyclemanaged_agent] AMV-L: Lifecycle-Managed Agent Memory for Tail-Latency Control in Long-Running LLM Systems: AMV-L manages agent memory items with utility-scored lifecycle tiers and bounded tier-aware retrieval, cutting p99 latency 4.4x and raising throughput
- [paper:bian2025_tokencake_kvcachecentric_serving] TokenCake: A KV-Cache-centric Serving Framework for LLM-based Multi-Agent Applications: TokenCake offloads idle agents' KV during function calls with predictive upload and partitions GPU KV memory by agent-graph and runtime priority, cutt
- [paper:bian2026_tokendance_scaling_multiagent] TokenDance: Scaling Multi-Agent LLM Serving via Collective KV Cache Sharing: TokenDance shares KV collectively across multi-agent All-Gather rounds and stores sibling caches as block-sparse diffs from a master copy (11-17x comp
- [paper:chang2026_from_llm_inference] From LLM Inference to Agentic Workloads: Characterization and Implications for Serving Systems: AgentSysBench characterizes ten agentic applications and finds task-aware serving, state offloading (4.6x less memory) and tool-result caching (35.2% 
- [paper:chatterjee2026_pace_keeping_right] PACE
