---
type: paper
node_id: paper:hong2026_contexture_runtime_context
title: "Contexture: Runtime Context Eviction for High-Throughput Agent Serving"
authors: ["Colin Hong", "Bryan Shan", "Wei Siong Pang", "Chengzhi Lu", "Xu Guo", "Nitin Shivaraman", "Tao Luo", "Esha Choukse", "Kisson Lin", "Dmitrii Ustiugov"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2611.26980"
  doi: null
  s2: null
tags: ["m3-kv", "m1-context", "runtime-eviction", "cross-cutting"]
added: 2026-11-27T16:45:51Z
---

# Contexture: Runtime Context Eviction for High-Throughput Agent Serving

## One-line thesis
Contexture separates harness history from model execution context and evicts tool outputs superseded by later operations when KV pressure and prefix residency justify it; SLO throughput +20-73%.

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

> LLM agents such as Hermes, OpenClaw, and Codex repeatedly resend growing execution histories, increasing shared GPU key-value (KV) cache demand in high-bandwidth memory (HBM). We show that shared KV capacity limits agent-serving throughput. Existing context-reduction methods lack global cache-state visibility, while runtime KV managers lack tool-execution information. Tracing tokens to their originating tool operations reveals that later operations supersede earlier outputs and associated turns, identifying 64% of recorded final-history tokens as removal candidates. We present Contexture, a harness- and model-agnostic architecture for runtime context eviction. Contexture separates the harness's full conversation history from the model's execution context, reducing subsequent requests' KV demand without modifying harness logic or model execution. It combines tool-execution information with global visibility into shared KV pressure and prefix residency: supersession identifies removal candidates, while runtime state determines when removal justifies sacrificing cached computation. This coordination reduces memory demand and decode KV traffic while limiting re-prefill interference with concurrent decoding, without additional model calls or training. Across two models, two harnesses, and two benchmarks, Contexture improves throughput under SLO by 20-73% over the best of no eviction, harness compaction, AgentDiet, and Continuum, and by 7-63% over observation masking in five of eight configurations, and reduces GPU energy per completed session by up to 11%. It also raises throughput under SLO by 23% over LMCache alone on H100. Live-agent experiments show a mean accuracy improvement of 1.4 percentage points over unloaded no eviction, with a worst-case loss of 3.7 points, while observation masking loses 3-28 points.

