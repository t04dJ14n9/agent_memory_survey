---
type: paper
node_id: paper:kang2025_acon_optimizing_context
title: "ACON: Optimizing Context Compression for Long-horizon LLM Agents"
authors: ["Minki Kang", "Wei-Ning Chen", "Dongge Han", "Huseyin A. Inan", "Lukas Wutschitz", "Yanzhi Chen", "Robert Sim", "Saravan Rajmohan"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2510.00615"
  doi: null
  s2: null
tags: ["m1-context", "summarization", "guideline-optimization"]
added: 2026-11-27T16:26:17Z
---

# ACON: Optimizing Context Compression for Long-horizon LLM Agents

## One-line thesis
ACON optimizes natural-language compression guidelines from failure analysis for both history and observation compression, cutting peak tokens 26-54% on AppWorld, OfficeBench and multi-objective QA, and distils the compressor.

## Problem / Gap
Unbounded context growth in long-horizon agents raises inference memory cost (KV cache) and distracts the model with irrelevant detail. Existing compression is brittle heuristics, or RL that updates model weights and so cannot be applied to proprietary API-based LLMs.

## Method
An LLM compressor rewrites the interaction history (when it exceeds threshold Thist) and the latest observation (when it exceeds Tobs), guided by a natural-language compression guideline P. The guideline is optimized by contrastive feedback: tasks the agent solves without compression but fails with it are analysed by an optimizer LLM (o3 by default), and the aggregated feedback updates P (utility-maximization step UT). A second pass over successful compressed runs asks which information was actually used, to shorten the context (compression-maximization step CO, giving UTCO). The optimized compressor is then distilled into a smaller model with a cross-entropy objective (LoRA) on cases where the teacher succeeded.

## Key Results
- AppWorld history compression, gpt-4.1 agent and compressor (Table 1, average over 168 tasks): ACON UTCO reaches 56.5 accuracy with 7.33 (x10^3) peak tokens, versus 56.0 accuracy and 9.93 peak tokens with no compression, and 43.5 accuracy and 6.93 peak tokens for naive Prompting (FIFO 45.8, Retrieval 27.4, LLMLingua 39.3).
- 8-objective QA: ACON surpasses the no-compression baseline in EM/F1 while reducing peak tokens by 54.5% and dependency by 61.5%; OfficeBench: peak context lowered by nearly 30% with accuracy above 74%.
- Distilled compressors (Qwen3-14B, Qwen3-8B, Phi-4) retain over 95% of the gpt-4.1 teacher's performance; Qwen3-14B as agent improves from 25.6% to 33.9% on AppWorld and from 0.158 to 0.23 EM on 8-objective QA.

## Assumptions
- ReAct-style agent on three multi-step benchmarks (AppWorld, OfficeBench, 8-objective QA), each requiring 10+ interaction steps; agent weights and agent prompt are fixed.
- Optimization needs a training set with and without compression runs, and success/failure signals per task; main experiments use gpt-4.1 as agent and compressor and o3 as optimizer; distillation uses 100 examples per domain.
- Cost is measured as steps, peak tokens and dependency; no wall-clock latency or serving-engine cache measurement is reported.

## Limitations / Failure Modes
- Admitted: evaluation is mainly on GPT models and controlled benchmarks; guideline optimization has no formal convergence guarantee; a gap remains between distilled models and the teacher.
- Admitted: compression itself adds computational overhead and latency, and history compression typically invalidates the existing KV-cache, forcing re-computation of the compressed sequence; KV-cache strategies for agentic workflows are left as future work.
- The CO step may slightly hurt accuracy depending on the environment (e.g. OfficeBench ACON UTCO 72.63 vs UT 74.74 accuracy for history compression).

## Reusable Ingredients
- Threshold-triggered compression of history (Thist) and observations (Tobs); ablation finds moderate values (4096 for history, 1024 for observation) give the best trade-off.
- Contrastive failure analysis (success without compression vs failure with compression) as a natural-language gradient for refining a compression prompt, with no weight updates.
- Teacher-to-small-model distillation of the compressor so the expensive LLM is reserved for the agent.

## Open Questions
- Can history compression be made KV-cache-aware so that a rewrite does not invalidate the cached prefix (the paper leaves KV-cache eviction/compression for agentic workflows to future work)?
- Do optimized guidelines transfer to non-GPT agents and to in-the-wild, multi-agent deployments (not evaluated)?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Representative context-management baseline that treats compression as a prompt-optimization problem independent of the agent model. Its own limitations section names KV-cache invalidation by history compression, which is exactly the coupling a joint context/memory/cache framework would govern.

## Abstract (original)

> Large language models (LLMs) are increasingly deployed as agents in dynamic real-world environments, where success depends on maintaining precise records of actions and observations. However, the resulting unbounded context growth in long-horizon agentic tasks makes two critical bottlenecks: prohibitive inference memory costs and reasoning degradation due to irrelevant information. Existing compression methods fail to fully address this, often relying on brittle heuristics or requiring parameter updates impractical for proprietary or large-scale LLMs. We introduce Agent Context Optimization (ACON), a unified framework that optimally compresses both observations and history into concise, informative representations. Distinct from prior works, ACON employs an optimization in natural language space: it iteratively refines compression guidelines based on failure analysis of the agent, ensuring critical state information is preserved without model fine-tuning. To further minimize computational overhead, we distill the optimized compressor into smaller models. Experiments on AppWorld, OfficeBench, and Multi-objective QA demonstrate that ACON reduces peak token usage by 26-54% while improving task success over existing compression baselines. Notably, it enables smaller LMs to function effectively as long-horizon agents, achieving up to 46% performance improvement by mitigating context distraction. Our code is available at https://github.com/microsoft/acon.

