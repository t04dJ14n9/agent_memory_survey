---
type: paper
node_id: paper:zhao2026_can_agent_harnesses
title: "Can Agent Harnesses and Inference Engines Hear Each Other? The HEAR Protocol for Agentic LLM Serving"
authors: ["Jiaqi Zhao", "Haodong Chen", "Jitai Hao", "Wei Zhao", "Jinghao Pang", "Qiang Huang", "Jun Yu"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2610.06597"
  doi: null
  s2: null
tags: ["m3-kv", "m1-context", "harness-engine", "cross-cutting"]
added: 2026-11-27T16:45:43Z
---

# Can Agent Harnesses and Inference Engines Hear Each Other? The HEAR Protocol for Agentic LLM Serving

## One-line thesis
HEAR is a bidirectional harness-engine protocol: the harness sends workflow intent and context lifecycles, the engine returns KV state and pressure; 2.23x lower median TTFT on SCBench.

## Problem / Gap
Serving decisions span two layers with complementary information: the harness knows workflow dependencies, context lifecycles and objectives, the engine sees queues, KV residency, resource pressure and execution modes. No shared control-plane abstraction connects them, so each optimization defines its own cross-layer signals and couples policies to particular harnesses and engines.

## Method
HEAR is a policy-independent bidirectional Harness-Engine protocol with four semantic message categories: Execution Description and Intent, and Execution Requirements and Control (harness to engine); State and Capabilities, and Execution Outcomes (engine to harness). It specifies message force (description vs instruction, preference vs requirement, observation vs guarantee, acceptance vs completion) and operation lifecycle, and attaches exchanges to requests, context versions or serving instances. Two policies instantiate it: Cache-Aware Runtime Coordination (harness waiting constraints and future-reuse intent plus engine KV residency and queue state, with a waiting Guard and Session-Aware retention) and role-specific inference configuration (mapping agent roles to engine modes such as vLLM, H2O, OmniKV, SnapKV via measured profiles).

## Key Results
- SCBench closed-loop multi-turn workload, Qwen3-8B on one RTX PRO 6000 (96-GiB L2 cache): Cache-Aware + Guard-40 vs FCFS gives 1.61x batch speedup and median TTFT reduced 2.23x (P95 1.45x); Cache-Aware raises prefix reuse from 19.2% (FCFS) to 87.6%.
- Mooncake trace replay, Qwen3-8B on one H100: Session-Aware raises reuse from 19.5% to 31.9% at 50% load; no policy dominates across loads (Cache-Aware best P50/throughput at 100% load, Session-Aware best tail latency and reuse).
- GLM-4.7-Flash on H100s: BrowseComp-Plus vLLM-H2O 1.23x end-to-end speedup (wall time 5.69 to 4.62 h; Judge accuracy 46.63% vs 46.15%); DeepResearchBench 2.45x end-to-end speedup, without observed task-quality degradation.

## Assumptions
- Harness can supply workflow intent (roles, stages, waiting constraints, future-reuse hints) and an engine exposes KV residency and queue state and supports the requested operations; HEAR does not itself reserve resources or guarantee residency.
- Workflow and model semantics are unchanged (HEAR only changes how requests are served); evaluations use Qwen3-8B (SCBench, Mooncake) and GLM-4.7-Flash (BrowseComp-Plus, DeepResearchBench) on single H100 or RTX PRO 6000 setups with vLLM.
- Memory-constrained, concurrent serving; SCBench workload is synthesized (Poisson session arrivals, sampled think times) since it lacks timestamps.

## Limitations / Failure Modes
- Paper states benefits are determined by the information and controls exposed by the serving stack, and that future-use-aware retention must be conditioned on live queue state or it degrades under overload; deferring cold requests raises maximum TTFT without the Guard.
- Evaluated with small open models on one or few GPUs and a LangGraph-based harness; no multi-node or production deployment (not evaluated).
- Protocol and cache-level coordination only: no memory-system (long-term, cross-session) policies or context compaction decisions evaluated (not evaluated).

## Reusable Ingredients
- Four-category message schema with message force and operation lifecycle (intent vs control, observation vs guarantee) as a harness-engine contract.
- Harness-side KV residency directory kept from engine KV events, with hot-request priority = -N_reuse and a waiting Guard threshold to bound starvation.
- Role-to-execution-mode selector calibrated from measured efficiency, capacity and quality profiles.

## Open Questions
- Can the HEAR message categories carry memory-layer semantics (what to persist, summarize or forget) in addition to context lifecycles and KV intent?
- How should the Guard threshold and Session-Aware retention adapt automatically to load, given that no single policy dominated across 50%, 75% and 100% load?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
A concrete candidate interface for the harness-engine boundary where a joint context/memory/cache framework would live: it already exchanges context lifecycles and KV state but leaves memory management out of scope.

## Abstract (original)

> LLM agents increasingly execute complex workflows involving multi-turn reasoning, tool use, and parallel agents. Efficient serving requires decisions that span two layers with complementary information: the agent harness understands workflow dependencies, context lifecycles, and execution objectives, whereas the inference engine observes request queues, KV-cache state, resource pressure, and execution capabilities. Existing interfaces do not systematically connect these views, limiting workflow-aware execution. HEAR, a bidirectional Harness--Engine Pairing protocol for agentic LLM serving. HEAR standardizes how the harness communicates workflow intent and execution requirements and how the engine returns runtime state, capabilities, and outcomes. By separating protocol semantics from optimization policies, HEAR supports diverse coordination strategies without changing workflow or model semantics. We instantiate HEAR for online cache-aware runtime coordination and workload-aware execution-mode selection for agent roles. Across four conversational and research-agent benchmarks under memory-constrained, concurrent serving, HEAR achieves a $1.61\times$ batch speedup and reduces median time-to-first-token by $2.23\times$ on SCBench. Mooncake shows that workflow intent and live engine state provide complementary benefits across load regimes. On BrowseComp-Plus and DeepResearchBench, workload-specific configurations yield $1.23\times$ and $2.45\times$ end-to-end speedups, respectively, without observed task-quality degradation. These results establish HEAR as a reusable coordination substrate for efficient agentic LLM serving.

