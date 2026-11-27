---
type: paper
node_id: paper:yu2026_agentic_memory_learning
title: "Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents"
authors: ["Yi Yu", "Liuyi Yao", "Yuexiang Xie", "Qingquan Tan", "Jiaqi Feng", "Yaliang Li", "Libing Wu"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2601.01885"
  doi: null
  s2: null
tags: ["m2-memory", "m1-context", "rl", "unified-ltm-stm"]
added: 2026-11-27T16:37:03Z
---

# Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents

## One-line thesis
AgeMem puts long- and short-term memory into the agent policy as tools (ADD/UPDATE/DELETE on LTM; RETRIEVE/SUMMARY/FILTER on context) and trains them with three-stage step-wise GRPO.

## Problem / Gap
Existing agents treat long-term memory (LTM) and short-term memory (STM) as separate modules, with static or heuristic STM and trigger- or manager-based LTM, so the two are optimized independently and combined ad hoc. Unified management faces heterogeneous LTM/STM functions, mismatched RL training paradigms, and reliance on an auxiliary expert LLM.

## Method
AgeMem exposes six memory tools in the agent's action space: ADD/UPDATE/DELETE on LTM and RETRIEVE/SUMMARY/FILTER on the context (STM). Training is a three-stage progressive RL (LTM construction, STM control under distractors, then integrated task use), with the context reset between stages 1 and 2. A step-wise GRPO propagates the final reward back to earlier memory decisions, with penalties for redundant storage, excessive tool usage and uncontrolled context expansion.

## Key Results
- Five benchmarks (ALFWorld, SciWorld, PDDL, BabyAI, HotpotQA): average 41.96% on Qwen2.5-7B-Instruct and 54.31% on Qwen3-4B-Instruct, the highest among LangMem, A-Mem, Mem0, Mem0g; gains of 4.82 and 8.57 percentage points over the best baselines (Mem0 and A-Mem), and 8.53 and 8.72 points from RL over AgeMem-noRL.
- Memory Quality on HotpotQA: 0.533 (Qwen2.5-7B-Instruct) and 0.605 (Qwen3-4B-Instruct), the highest among compared methods.
- Prompt tokens on HotpotQA vs STM replaced by RAG (AgeMem-RAG): 2,117 vs 2,186 (-3.1%) on Qwen2.5-7B-Instruct and 2,191 vs 2,310 (-5.1%) on Qwen3-4B-Instruct.

## Assumptions
- Memory Quality is scored by an LLM-based evaluator against HotpotQA ground-truth facts; RL fine-tuning only on the HotpotQA training set, then evaluated directly on all five datasets (zero-shot transfer).
- Small open backbones (Qwen2.5-7B-Instruct, Qwen3-4B-Instruct); agents built on Agentscope and fine-tuned with the Trinity framework.
- A fixed set of six memory tools; STM tools act on message text in the context.

## Limitations / Failure Modes
- Paper admits a fixed tool set, controlled benchmarks rather than persistent long-term dialogue or real-user interaction, and training trajectories sourced only from HotpotQA.
- No KV-cache, prefix-reuse or serving-engine measurement; efficiency is reported only as prompt token count (not evaluated).
- Only 3.1% to 5.1% prompt-token reduction vs RAG-based STM, a modest context saving.

## Reusable Ingredients
- Unified tool interface that puts LTM writes and context edits (SUMMARY, FILTER, RETRIEVE) in one policy action space.
- Three-stage curriculum with context reset between stages, to force retrieval from LTM during training.
- Step-wise GRPO credit assignment over discontinuous memory-operation trajectories, with reward penalties on redundant storage and context expansion.

## Open Questions
- Can the learned FILTER/SUMMARY decisions account for KV-prefix residency and re-prefill cost, rather than only token count?
- Does the learned policy hold up in persistent multi-session dialogue where the paper says evaluation is still needed?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
A learned, single-policy controller for both memory writes and context edits, the closest example of joint context-memory governance in Module 2. It is cache-blind, so it marks where cache-aware cost signals would plug into a joint framework.

## Abstract (original)

> Large language model (LLM) agents face fundamental limitations in long-horizon reasoning due to finite context windows, making effective memory management critical. Existing methods typically handle long-term memory (LTM) and short-term memory (STM) as separate components, relying on heuristics or auxiliary controllers, which limits adaptability and end-to-end optimization. In this paper, we propose Agentic Memory (AgeMem), a unified framework that integrates LTM and STM management directly into the agent's policy. AgeMem exposes memory operations as tool-based actions, enabling the LLM agent to autonomously decide what and when to store, retrieve, update, summarize, or discard information. To train such unified behaviors, we propose a three-stage progressive reinforcement learning strategy and design a step-wise GRPO to address sparse and discontinuous rewards induced by memory operations. Experiments on five long-horizon benchmarks demonstrate that AgeMem consistently outperforms strong memory-augmented baselines across multiple LLM backbones, achieving improved task performance, higher-quality long-term memory, and more efficient context usage.

