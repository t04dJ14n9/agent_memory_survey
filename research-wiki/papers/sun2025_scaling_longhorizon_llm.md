---
type: paper
node_id: paper:sun2025_scaling_longhorizon_llm
title: "Scaling Long-Horizon LLM Agent via Context-Folding"
authors: ["Weiwei Sun", "Miao Lu", "Zhan Ling", "Kang Liu", "Xuesong Yao", "Yiming Yang", "Jiecao Chen"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2510.11967"
  doi: null
  s2: null
tags: ["m1-context", "folding", "kv-rollback", "rl"]
added: 2026-11-27T16:26:24Z
---

# Scaling Long-Horizon LLM Agent via Context-Folding

## One-line thesis
Context-Folding gives agents branch/return actions that fold a sub-trajectory into a summary and roll the KV cache back to the branch point; FoldGRPO trains it, matching ReAct with a 10x smaller active context.

## Problem / Gap
ReAct-style agents append the whole history to one ever-growing context, which degrades performance in long contexts and costs efficiency (quadratic attention, KV-cache overhead). Summary-based methods abruptly disrupt the working context, and multi-agent systems rely on handcrafted, problem-specific workflows that resist end-to-end optimization.

## Method
The agent calls two tools: branch(description, prompt) opens a separate working context for a sub-task, and return(message) folds the branch so only its summary is appended to the main thread; at inference the KV-cache is rolled back to the branch position where the prefix matches. It runs in a plan-execution loop with nested branches disabled. FoldGRPO extends GRPO with folded contexts and token-level process rewards: an Unfolded Token Penalty (-1 when the main thread exceeds 50% of the context limit), an Out-scope Penalty (-0.2, judged by GPT-5-nano) and a Failure Penalty (-1).

## Key Results
- Seed-OSS-36B-Instruct, 32K active context with up to 10 branches: Folding Agent + RL (FoldGRPO) reaches pass@1 0.620 on BrowseComp-Plus (N=150) and 0.580 on SWE-Bench Verified (N=500), vs ReAct 327K + GRPO 0.540 / 0.574, Summary Agent + GRPO 0.527 / 0.550, and ReAct 327K baseline 0.478 / 0.552.
- FoldGRPO vs plain GRPO on the folding agent: Finish 0.935 vs 0.738 and Scope 0.895 vs 0.762 on BrowseComp-Plus; main trajectory cut to about 8K tokens while processing over 100K in total (over 90% context compression).
- Under combined-question tasks the folding agent adaptively uses an average of 32.6 branches on 50-question tasks although trained with at most 10 branches.

## Assumptions
- Tasks decompose into localized sub-tasks with verifiable rewards (deep research on BrowseComp-Plus with 680 train / 150 eval instances; agentic SWE with 740 training instances evaluated on SWE-Bench Verified).
- Single base model Seed-OSS-36B-Instruct trained with VeRL (50 steps, about 2 epochs, batch size 32, group size 8); greedy decoding at inference; main and branch agents interleave rather than run in parallel.

## Limitations / Failure Modes
- Admitted: parallel branching reached 0.6133 Pass@1, similar to the single-branch agent, and whether folding benefits from parallelism is left open; performance plateaus beyond 320K tokens; hierarchical (multi-layer) folding is future work.
- The KV-cache rollback is described as making inference efficient, but only training time is compared (ReAct 327K needs longer per-step time; Figure 8 labels 1.52x and 1.43x); inference latency and cache-hit rates are not reported (not evaluated).
- Requires RL training with an LLM judge (GPT-5-nano) for the out-of-scope reward; without RL the folding agent (0.420 / 0.492) trails the 327K ReAct baseline on BrowseComp-Plus.

## Reusable Ingredients
- branch/return as agent-callable context-management tools, with KV-cache rollback to the branch-point prefix and all agents sharing the same context prefix.
- Token-level process rewards (Unfolded Token Penalty, Out-scope Penalty, Failure Penalty) added to the GRPO advantage to teach context-management behavior.
- Difficulty-stratified and combined-question evaluation to test length generalization.

## Open Questions
- Does KV-cache rollback at return yield measurable inference-latency and cache-hit gains in a serving engine, beyond the training-time speedup reported?
- Can folds themselves be folded (multi-layer folding), and do breadth-first tasks benefit from parallel branching where depth-first BrowseComp-Plus did not?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
A learned, agent-initiated context policy whose fold operation is explicitly tied to KV-cache rollback, making it a key example of context management and cache reuse being co-designed. Its absence of serving-side measurements marks an entry point for a framework that governs context, memory and cache jointly.

## Abstract (original)

> Large language model (LLM) agents are fundamentally constrained by context length on long-horizon tasks. We introduce Context-Folding, a framework that empowers agents to actively manage their working context. An agent can procedurally branch into a sub-trajectory to handle a subtask and then fold it upon completion, collapsing the intermediate steps while retaining a concise summary of the outcome. To make this behavior learnable, we develop an end-to-end reinforcement learning framework FoldGRPO with specific process rewards to encourage effective task decomposition and context management. On complex long-horizon tasks (Deep Research and SWE), our folding agent matches or outperforms the ReAct baselines while using an active context 10$\times$ smaller and significantly outperforms models that rely on summarization-based context management.

