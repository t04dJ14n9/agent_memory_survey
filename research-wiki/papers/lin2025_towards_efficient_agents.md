---
type: paper
node_id: paper:lin2025_towards_efficient_agents
title: "Towards Efficient Agents: A Co-Design of Inference Architecture and System"
authors: ["Weizhe Lin", "Hui-Ling Zhen", "Shuai Yang", "Xian Wang", "Renxi Liu", "Hanting Chen", "Wangze Zhang", "Chuansai Zhou", "Yiming Li", "Chen Chen", "Xing Li", "Zhiyuan Yang", "Xiaosong Li", "Xianzhi Yu", "Zhenhua Dong", "Mingxuan Yuan", "Yunhe Wang"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2512.18337"
  doi: null
  s2: null
tags: ["cross-cutting", "c-m-k", "co-design"]
added: 2026-11-27T16:52:23Z
---

# Towards Efficient Agents: A Co-Design of Inference Architecture and System

## One-line thesis
AgentInfer co-designs agent inference architecture and system: dual-model reasoning, cache-aware scheduling, speculative decoding from multi-session semantic memory, and asynchronous memory compression (1.8-2.5x speedup).

## Problem / Gap
Agent latency comes from the accumulated cost of reasoning loops, context growth and tool interactions, not from isolated per-token inference, so per-token optimizations (quantization, summarization, SJF scheduling) can backfire. The paper shows these standard techniques raise retries, interaction turns or KV-cache evictions for long-context agents (15% hit rate above 32K tokens under SJF).

## Method
AgentInfer combines four modules: AgentCollab (a large model plans and rescues stalled trajectories, a small model runs most Think steps, switched by a self-reported PROGRESS check), AgentSched (a shadow-price controller that blends SJF with KV-cache-preserving scheduling), AgentSAM, and AgentCompress. AgentCompress asynchronously distills the reasoning/environment memory with a small model (triggered when context exceeds 5K tokens and a search loop completes) and keeps the reasoning memory; the KV of the reconstructed context is calculated asynchronously before it takes effect, to avoid KV re-computation cost due to prefix changes of many originally cached tokens as well as the summarized content. AgentSAM builds a suffix automaton for speculative decoding by merging the current session's context with the top-K most semantically similar historical contexts from other sessions, retrieved from a centralized repository of past prompts and LLM responses and weighted by similarity.

## Key Results
- Full stack on BrowseComp-zh (DeepDiverV2-38B, TP8; 7B collaborator TP2): overall QPS vs. baseline 1.97x at Nparallel = 4 and 2.52x at Nparallel = 16 with all four components (Table 13).
- AgentCompress on BrowseComp-zh: token consumption reduced by over 50% and end-to-end latency cut by 6-42% depending on load; accuracy 18.30% (Google Search baseline) vs. 21.80% (Search Compression) and 19.03% (Context Compression).
- AgentSAM vs. no speculative decoding (TP=2, batch 4): end-to-end latency -21.2% (LLM latency -26.0%) vs. -16.3% (-20.7%) for plain SAM; AgentSched vs. FCFS: average KV cache hit rate 63% to 72%, end-to-end latency 0.904x.

## Assumptions
- Validated on Deep Research agents (BrowseComp-zh; openPangu-DeepDiverV2 models; vLLM-Ascend on Ascend 910B3 NPUs); the paper states the principles apply to other agents (e.g., coding, dialogue) but does not test them.
- Cross-session memory is a centralized repository of prompts and responses from all users and sessions; in evaluation it is built from the generated sequences of all other BrowseComp-zh questions, excluding the current one.
- Retained reasoning memory is required: keeping only compressed context memory doubled search iterations (about 1.8x end-to-end latency).

## Limitations / Failure Modes
- Compression slightly increases agent trajectory turns, which the authors attribute possibly to summary information loss or train/inference distribution shift, reducing potential gains.
- AgentSAM's marginal speedup shrinks at high concurrency because speculative decoding is often deactivated for very large batches.
- Staleness, privacy or cross-user leakage of the shared cross-session memory (not evaluated); no ablation isolating asynchronous KV pre-calculation from synchronous recomputation (not evaluated).

## Reusable Ingredients
- Asynchronous compaction that pre-computes the KV of the rewritten context before swapping it in, while retaining reasoning memory and distilling only environment-interaction memory.
- Shadow-price scheduler score (a x hit - (b + lambda) x need_eff + c x wait) that moves between SJF and KV-aware modes with KV demand/capacity pressure.
- Merged suffix automaton over session plus top-K similar cross-session contexts as a cross-session memory source for speculative decoding.

## Open Questions
- Does the asynchronous KV-precompute-then-swap pattern remain beneficial when compaction is triggered by the model or by memory governance rather than a fixed 5K-token threshold?
- How should cross-session speculative-decoding memory be governed (selection, expiry, isolation between users) when it also serves as agent memory?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
A systems-level example that couples context compression (AgentCompress), cross-session memory reuse (AgentSAM) and KV-cache-aware scheduling (AgentSched) in one stack, which is the C-M-K coupling the survey targets. Its only explicit link between compression and KV is the asynchronous KV pre-calculation; joint governance of what is compressed, remembered and cached is not addressed.

## Abstract (original)

> The rapid development of large language model (LLM)-based agents has unlocked new possibilities for autonomous multi-turn reasoning and tool-augmented decision-making. However, their real-world deployment is hindered by severe inefficiencies that arise not from isolated model inference, but from the systemic latency accumulated across reasoning loops, context growth, and heterogeneous tool interactions. This paper presents AgentInfer, a unified framework for end-to-end agent acceleration that bridges inference optimization and architectural design. We decompose the problem into four synergistic components: AgentCollab, a hierarchical dual-model reasoning framework that balances large- and small-model usage through dynamic role assignment; AgentSched, a cache-aware hybrid scheduler that minimizes latency under heterogeneous request patterns; AgentSAM, a suffix-automaton-based speculative decoding method that reuses multi-session semantic memory to achieve low-overhead inference acceleration; and AgentCompress, a semantic compression mechanism that asynchronously distills and reorganizes agent memory without disrupting ongoing reasoning. Together, these modules form a Self-Evolution Engine capable of sustaining efficiency and cognitive stability throughout long-horizon reasoning tasks. Experiments on the BrowseComp-zh and DeepDiver benchmarks demonstrate that through the synergistic collaboration of these methods, AgentInfer reduces ineffective token consumption by over 50%, achieving an overall 1.8-2.5 times speedup with preserved accuracy. These results underscore that optimizing for agentic task completion-rather than merely per-token throughput-is the key to building scalable, efficient, and self-improving intelligent systems.

