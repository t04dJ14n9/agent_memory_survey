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
## Key Papers (10 total)
- [paper:li2025_efficient_multiadapter_llm] Efficient Multi-Adapter LLM Serving via Cross-Model KV-Cache Reuse with Activated LoRA: Extending vLLM with Activated LoRA (aLoRA), base-aligned block hashing, and activation-aware masking enables cross-model KV-cache reuse across multi-t
- [paper:li2026_memt10_towards_memorynative] MemT-1.0: Towards Memory-Native Evolution: MemT-1.0 builds memory-native foundation models using Gated DeltaNet-2 token-level updates and Mixture-of-Storage, achieving 1.86x faster inference an
- [paper:li2026_user_engram_internalizing] User as Engram: Internalizing Per-User Memory as Local Parametric Edits: User as Engram stores per-user facts as surgical, composable edits in an Engram model's hash-keyed memory table while sharing one reasoning adapter, a
- [paper:liu2026_livemem_maintaining_memory] LiveMem: Maintaining Memory State Continuity in Long-Running LLM Inference: LiveMem augments full-attention LLMs with a fixed-capacity persistent memory state and state-aware serving to maintain information continuity after ac
- [paper:ramesh2026_can_assistant_really] Can an AI Assistant Really Forget? Auditable Deletion from Addressable Memory: Auditable deletion via a support-vector gate in frozen Gemma 3 removes exchange-specific memory rows with under 2% perplexity cost, though per-record 
- [paper:wang2026_memory_cache_exact] Memory as a cache: Exact context reuse and deletion by construction: SMem encodes context blocks independently and attends to their union via cross-attention, making KV memory composable at arbitrary block positions and
- [paper:xie2026_can_agents_forget] Can Agents Forget When Asked? A Benchmark for Memory Unlearning in LLM Agents: Bemula benchmarks explicit memory unlearning across six mainstream LLM agent memory systems, r
