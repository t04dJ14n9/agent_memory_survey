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
Agent sessions resend growing histories, so shared KV capacity in HBM caps agent-serving throughput (halving the H200 KV pool cuts peak throughput by about 40%). Harness-level context reduction lacks cache-state visibility, while runtime KV managers cannot shorten the history and lack tool-execution information.

## Method
A tracker maps tool operations and targets to supersession rules (a later read/edit of a file supersedes earlier observations; a rerun supersedes earlier output), marking superseded outputs and their turns as removal candidates without extra model calls; candidates mature after a grace window of 2 rounds by default. A Session Evictor, implemented in vLLM 0.26 (about 7K lines of Python), commits removal at once if no cached KV follows the earliest removal point, otherwise defers until pool pressure exceeds a threshold and the invalidated cached computation is justified. The harness keeps its full history while the runtime filters the model's execution context.

## Key Results
- Supersession identifies 64% of tokens in recorded final histories as removal candidates.
- Throughput under SLO (p90 slowdown 10x vs unloaded no-eviction) improves 20-73% over the best of no eviction, compaction, AgentDiet and Continuum, across 8 configurations (Qwen3.8-27B on H200, Qwen3.6-35B-A3B MoE on H100; Hermes and OpenClaw; Terminal-Bench 2.1 and SWE-Atlas-QnA); 23% over LMCache alone on H100 (Qwen MoE, Hermes, Terminal-Bench); GPU energy per completed session down by up to 11%.
- Observation masking beats Contexture by 6-25% throughput in three Qwen MoE configurations at 9-28 points lower task accuracy; live-agent accuracy is +1.4 points on average over unloaded no eviction, worst case -3.7.

## Assumptions
- Throughput numbers come from replaying recorded sessions (fixed trajectories); fully live execution showed 9-13% lower throughput for Contexture, which still keeps a 13% advantage under the 10x p90 slowdown SLO (Qwen, Hermes, TB2.1).
- Hybrid linear/full-attention models with FP8 weights on vLLM 0.26, KV pools of six to seven full 262K-token contexts; the harness forwards a session ID in each request.
- Tool outputs are tracked by name and arguments; evaluated sessions reach 100K to 228K tokens of context at p90.

## Limitations / Failure Modes
- Prototype has supersession rules only for sandbox and file tools; external and MCP services are out of scope.
- Eviction can remove information the agent still needs; the grace window mitigates this, and accuracy loss reaches 3.7 points in the worst live case.
- Replay excludes behavioral changes induced by eviction; no memory-layer or cross-session long-term memory component is evaluated (not evaluated).

## Reusable Ingredients
- Origin-based supersession rules over tool operations and targets, a model-free selector for removable history.
- Cache-aware commit rule: commit immediately when no cached KV follows the removal point, otherwise defer until pool pressure and prefix residency justify re-prefill.
- Residency probe (fewer than 100 lines in the engine core) exposing cached-prefix state to a session-level evictor.

## Open Questions
- Can supersession extend beyond file and shell tools to external or MCP tool outputs without an agent-side signal?
- How should supersession interact with a memory store that may need to retain evicted observations as durable facts?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
A working example of context management coordinated with cache state: tool-execution knowledge decides what to drop and KV pressure and prefix residency decide when. It treats evicted history as discardable, with no memory tier, which marks the gap between context eviction and memory governance.

## Abstract (original)

> LLM agents such as Hermes, OpenClaw, and Codex repeatedly resend growing execution histories, increasing shared GPU key-value (KV) cache demand in high-bandwidth memory (HBM). We show that shared KV capacity limits agent-serving throughput. Existing context-reduction methods lack global cache-state visibility, while runtime KV managers lack tool-execution information. Tracing tokens to their originating tool operations reveals that later operations supersede earlier outputs and associated turns, identifying 64% of recorded final-history tokens as removal candidates. We present Contexture, a harness- and model-agnostic architecture for runtime context eviction. Contexture separates the harness's full conversation history from the model's execution context, reducing subsequent requests' KV demand without modifying harness logic or model execution. It combines tool-execution information with global visibility into shared KV pressure and prefix residency: supersession identifies removal candidates, while runtime state determines when removal justifies sacrificing cached computation. This coordination reduces memory demand and decode KV traffic while limiting re-prefill interference with concurrent decoding, without additional model calls or training. Across two models, two harnesses, and two benchmarks, Contexture improves throughput under SLO by 20-73% over the best of no eviction, harness compaction, AgentDiet, and Continuum, and by 7-63% over observation masking in five of eight configurations, and reduces GPU energy per completed session by up to 11%. It also raises throughput under SLO by 23% over LMCache alone on H100. Live-agent experiments show a mean accuracy improvement of 1.4 percentage points over unloaded no eviction, with a worst-case loss of 3.7 points, while observation masking loses 3-28 points.

