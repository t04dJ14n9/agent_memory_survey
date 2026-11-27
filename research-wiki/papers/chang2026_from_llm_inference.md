---
type: paper
node_id: paper:chang2026_from_llm_inference
title: "From LLM Inference to Agentic Workloads: Characterization and Implications for Serving Systems"
authors: ["Chaokun Chang", "Yukun Zhou", "Kaihua Fu", "Dakai An", "Tianyu Feng", "Hanfeng Lu", "Sheng Yao", "Pu Guo", "Yinghao Yu", "Yizhou Shan", "Bo Li", "Binhang Yuan", "Wei Wang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2608.15127"
  doi: null
  s2: null
tags: ["m3-kv", "analysis", "characterization"]
added: 2026-11-27T16:46:31Z
---

# From LLM Inference to Agentic Workloads: Characterization and Implications for Serving Systems

## One-line thesis
AgentSysBench characterizes ten agentic applications and finds task-aware serving, state offloading (4.6x less memory) and tool-result caching (35.2% redundant searches removed) pay off.

## Problem / Gap
_TODO._

## Method
_TODO._

## Key Results
_TODO._

## Assumptions
_TODO._

## Limitations / Failure Modes
_TODO._

## Reusable Ingredients
_TODO._

## Open Questions
_TODO._

## Claims
_TODO._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
_TODO._

## Abstract (original)

> Agentic applications are shifting AI serving from isolated model inference to long-running workloads in which LLMs coordinate tools, environments, and persistent state. However, the system behavior of these workloads---where latency, cost, and bottlenecks arise---remains poorly characterized, leaving serving systems to rely on assumptions built for conventional inference. We present AgentSysBench, a benchmark suite and measurement toolkit with ten representative agentic applications and unified systems-level instrumentation. Across controlled deployments and production traces, we identify six properties that distinguish agentic workloads from conventional LLM serving: (1) execution is heavyweight and stateful, with non-LLM components dominating latency in 5 of 10 applications and sandbox working-set memory peaking at 28 GB per session; (2) applications compose components with heterogeneous resource affinity---GPU-bound inference, memory-bound retrieval, CPU-bound sandboxes---whose task latencies diverge by up to 32x; (3) bottlenecks shift across requests, models, and deployments; (4) production sessions hold state idle for minutes to hours between active steps; (5) a control-plane tax---auxiliary LLM calls and context overhead from tool schemas and observations---crowds out productive compute and context; and (6) production traces from three applications reveal heavy cross-request redundancy in search queries and web fetches, exposing a large caching opportunity. Four design explorations demonstrate that these findings are actionable: task-aware serving reduces latency by 29--40%, communication-aware placement by up to 4.5x, state offloading reduces memory usage by 4.6x, and tool-result caching removes 35.2% of redundant search calls and saves 19.3% of aggregate search latency.

