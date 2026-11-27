---
type: paper
node_id: paper:lindenbauer2025_complexity_trap_simple
title: "The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management"
authors: ["Tobias Lindenbauer", "Igor Slinko", "Ludwig Felder", "Egor Bogomolov", "Yaroslav Zharov"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2508.21433"
  doi: null
  s2: null
tags: ["m1-context", "observation-masking", "summarization", "analysis"]
added: 2026-11-27T16:26:06Z
---

# The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management

## One-line thesis
In SWE-agent on SWE-bench Verified, masking old observations halves cost relative to the raw agent and matches LLM summarization's solve rate; summarization elongates trajectories and its calls get little cache reuse.

## Problem / Gap
Software-engineering agents accumulate long, expensive histories, and state-of-the-art agents (OpenHands, Cursor) use LLM-based summarization. It was unclear whether this complexity beats simply omitting older observations, and context management had been treated as an implementation detail rather than a research question.

## Method
A controlled comparison of three strategies inside SWE-agent: Raw Agent; Observation Masking, a rolling window that replaces observations older than M turns with a placeholder while keeping all reasoning and actions; and LLM-Summary, where a summarizer LLM folds N turns at a time into a running summary and leaves the last M turns unaltered. A hybrid applies masking while turns accumulate and defers summarization (N=43, M=W=10). Experiments span five model configurations and probe generality on OpenHands.

## Key Results
- SWE-agent on SWE-bench Verified, Qwen3-Coder 480B: Observation Masking 54.8% solve rate at $0.61 per instance (-52.7%) vs Raw Agent 53.4% at $1.29, and LLM-Summary 53.8% at $0.64.
- Trajectory elongation: with Gemini 2.5 Flash, mean trajectory length is 52 turns under LLM-Summary vs 44 under Observation Masking and 50 for Raw Agent; summary generation costs up to 7.2% of instance cost, and each summarization call has a unique turn sequence, limiting cache reuse to the summary system prompt.
- Hybrid (Qwen3-Coder 480B, SWE-bench Verified-50) cuts cost by 7% vs Observation Masking and 11% vs LLM-Summary and improves solve rate by 2.6 percentage points; with naive N=21, M=W=10 it degrades cost efficiency due to compounding KV cache inefficiencies.

## Assumptions
- Software-engineering workload (SWE-bench Verified) with ReAct/CodeAct agents, turn limit 250, where context skews heavily toward verbose environment observations.
- Models: Qwen3-32B (thinking and non-thinking), Qwen3-Coder-480B-A35B-Instruct-FP8 served with vLLM on eight H200 GPUs, and Gemini 2.5 Flash via API (thinking budget 0 or 800 tokens).
- Cost is API/instance cost with cache hits priced cheaper than misses; window M=10 was tuned on SWE-agent.

## Limitations / Failure Modes
- Admitted: only the SE domain, whose verbose tool outputs favor masking; may not generalize to domains with succinct interactions. Both strategies use non-adaptive heuristic triggers (fixed window, fixed turn schedule) agnostic to relevance or subgoals.
- Admitted: window size M is scaffold-specific; reusing the SWE-agent optimum on OpenHands degrades masking drastically until retuned. Generality across scaffolds rests on a 50-instance slice with Gemini 2.5 Flash.
- With Gemini 2.5 Flash (thinking), both strategies lose solve rate vs Raw Agent (masking 36.4 vs 40.4, summary 31.4).

## Reusable Ingredients
- Rolling-window observation masking with a placeholder as a strong, cheap baseline for any context-management comparison.
- Cost decomposition into trajectory elongation and summary-generation cost (with cache-hit vs cache-miss pricing), plus 95% bootstrap confidence intervals for solve rate and instance cost.
- Hybrid schedule: mask while turns accumulate and defer summarization as a last resort for bounding very long trajectories.

## Open Questions
- Do adaptive triggers that account for observation staleness or agent subgoals beat fixed-window masking and fixed-schedule summarization (the paper names the fixed triggers as a limitation)?
- Does masking still match summarization in domains with short, succinct observations (not evaluated)?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Provides the simple-baseline bar that any context-management mechanism in the survey must beat, and is one of the few context papers that accounts for cache-hit pricing in its cost analysis. Its finding that summarization breaks cache reuse and hybrids can compound KV cache inefficiencies is direct evidence for jointly governing context policy and cache.

## Abstract (original)

> Large Language Model (LLM)-based agents solve complex tasks through iterative reasoning, exploration, and tool-use, a process that can result in long, expensive context histories. While state-of-the-art Software Engineering (SE) agents like OpenHands or Cursor use LLM-based summarization to tackle this issue, it is unclear whether the increased complexity offers tangible performance benefits compared to simply omitting older observations. We present a systematic comparison of these approaches within SWE-agent on SWE-bench Verified across five diverse model configurations. Moreover, we show initial evidence of our findings generalizing to the OpenHands agent scaffold. We find that a simple environment observation masking strategy halves cost relative to the raw agent while matching, and sometimes slightly exceeding, the solve rate of LLM summarization. Additionally, we introduce a novel hybrid approach that further reduces costs by 7% and 11% compared to just observation masking or LLM summarization, respectively. Our findings raise concerns regarding the trend towards pure LLM summarization and provide initial evidence of untapped cost reductions by pushing the efficiency-effectiveness frontier. We release code and data for reproducibility.

