---
type: paper
node_id: paper:sha2026_octopus_one_brain
title: "Octopus: One Brain, Many Branches for Latent-KV Multi-Agent Reinforcement Learning"
authors: ["Tianming Sha", "Junnan Li", "Siqi Zhao"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2611.06956"
  doi: null
  s2: null
tags: ["cross-cutting", "c-m-k", "multi-agent", "rl"]
added: 2026-11-27T16:52:16Z
---

# Octopus: One Brain, Many Branches for Latent-KV Multi-Agent Reinforcement Learning

## One-line thesis
Octopus executes a single agent episode as a GPU-resident DAG over KV and recurrent-state cursors (fork/rewind/read_thread), trained end-to-end with DAG-GRPO; all state is episode-scoped.

## Problem / Gap
Flat append-only episodes cap a 4B agent at 26.0% on BrowseComp-Plus (32K ReAct) and 32.1% with a 143K window under GRPO, because failed detours stay in the window (only 40.8K tokens, 28.5% of capacity, are used). In-place edits break prefix KV caching and hybrid recurrent states, all-layer KV splicing across siblings hijacks 55.2%-57.9% of post-read turns, and prior branching RL returns only re-encoded text summaries.

## Method
An episode is a cursor-addressed DAG G = (V, E_tree, E_mount): each vertex is an immutable cursor onto reference-counted KV pages and recurrent state in a server-resident GPU radix tree, driven by five primitives (fork in O(1) with a fresh 32,768-token budget and 2,048-token answer reserve, rewind to a recurrent checkpoint, read_thread, wait, done). read_thread mounts a sibling's KV pages in zero copy into the 8 full-attention layers only; the 24 Gated DeltaNet layers skip the span, and the reader's next position jumps to max(pos_next, max mounted pos_end + 1) so no key is in its causal future and no rotation or copy is needed. Mounted spans are pinned by page reference counts and re-prefilled from cursor metadata if evicted; new episode admission is gated at 0.75 KV-pool utilization. Training packs the whole prefix tree into one forward-backward pass (up to 262K tokens) with DAG-GRPO: RLOO group advantage on a binary reward, a prefix-deduplicating loss mask (each token owned by one leaf), and rank-64 LoRA K/V projections kept differentiable across mount edges.

## Key Results
- Runtime (447,993 live H200 prefill batches): 89.59% GPU KV hit rate; wire traffic 662.3 MB to 11.5 MB (-98.3%); 128K prompt assembly 358.5 ms to 1.44 ms (249x); the in-place-edit baseline (CLM+SCR) re-prefills 41.8%. Cross-branch mounting (366 live mounts, 947 probes, Qwen3.5-4B): 0 extra KV pages, 92.2% of full-text answer information retained, off-task hijacking 57.9% to 2.7% (21x), policy drift dNLL +0.196 to +0.007 (29x); rollout-training KL 0.0142 to 4.45e-4 (32x).
- Task (Qwen3.5-4B, sparse BM25): BrowseComp-Plus 49.6% (95% CI [46.2, 53.0]) vs 26.0% (32K ReAct) and 32.1% (143K GRPO); OpenResearcher validation 51.2%; disabling fork at test time on the same weights drops BCP 50.8% to 29.1% (571 paired queries). Compared with 9B context-editing RL 42.5% and snippet-only o3 49.3%.
- Compute: 2.00 inference PFLOPs per query (PF/Q) vs 0.33 for 32K ReAct and 1.34 for CLM+SCR (42.5%); 329.2K tokens explored (199.0K net) per query, 19,251 generated tokens with a 9,919-token critical path (1.94x).

## Assumptions
- Memory is episode-scoped in-episode state: KV cursors and recurrent states of one episode, not an agent memory store; the paper's "memory manager" is a GPU KV-page memory manager. Single homogeneous backbone per episode, single-node GPU pools (141GB GPUs, 1.94M-token KV pool, up to 524 resident cursors per GPU at max 10 workers).
- Runtime: Octopus is described as its own co-designed serving runtime and trainer; SGLang is named as the rollout/serving engine whose log-probabilities the trainer matches (|dlog pi| = 0.0038) and whose serving weights it aligns with. Not stated in source: whether Octopus is a fork or extension of SGLang.
- Target models mix recurrent and full-attention layers (Qwen3.5: 8 full-attention + 24 GDN). For pure transformers it mounts only a sparse middle-layer subset (9 of 36 in Qwen3-4B-Base), reported only as 96.9% argmax agreement with full-context replay in serving; Granite-4.0-H (Mamba-2 hybrid) 98.5%.
- Deep-search tasks with search and paginated 8K-token open tools; training on 3,040 OpenResearcher queries with binary outcome reward, G = 8, batch 16, one epoch (step 45), worker cap 10.

## Limitations / Failure Modes
- Memory scope (limitations section): "mounted KV pages are reclaimed at episode end"; consolidating branch KV into persistent cross-episode memory banks or continual LoRA is listed as future work, as are heterogeneous multi-model branching and multi-node tiering of cursors. There is no cross-session memory and no harness-level memory management.
- Runtime overhead and sharing: the text reports no isolated cost of DAG/cursor management and no end-to-end latency or throughput comparison against a baseline engine; the only cost figures are PF/Q (2.00 vs 0.33 for 32K ReAct), a ~0.1 s startup chat-template probe, and admission gating (P90 KV load 74.5% vs 98%-99% unbounded, which had 14.7%-46.1% episode timeouts; 154 concurrent decoding threads per GPU at 1,044.5 tok/s P90). Evaluation is not multi-tenant: concurrent episodes belong to one job with one backbone ("tenant" never appears in the text).
- Evaluation scope: one 4B backbone, one task family (BrowseComp-Plus and OpenResearcher), training-set-to-BCP transfer only; 39.0% of episodes hit the 10-worker cap, so scaling is budget-limited; tree-size loss normalization (1/Z_i) softens penalties on failed large trees; baselines mix retrievers and tools (dense retrieval, search-only), so cross-system comparisons are not like-for-like.

## Reusable Ingredients
- Immutable cursors over ref-counted radix KV plus recurrent snapshots: O(1) fork, exact rewind, and an O(|dm|) incremental wire protocol with a ~0.1 s startup template probe giving bit-exact tokenization across seven model families (18,344 test turns).
- Layer-selective zero-copy KV mount with a monotonic position jump instead of copy-and-rotate; pinned by ref counts and re-prefilled from cursor metadata on eviction.
- KV-aware episode admission (gate at 0.75 pool utilization: zero timeouts over 1,304 episodes) and the prefix-deduplicating ownership loss mask with differentiable mount edges.

## Open Questions
- Can pinned branch KV and recurrent checkpoints outlive the episode as long-term agent memory, and with what eviction, staleness and deletion policy? The paper only names cross-episode memory banks as future work.
- Does hijack-free mounting and the 89.59% hit rate hold when the engine is shared by heterogeneous models or independent tenants rather than one RL job?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Octopus is an engine-level C-K co-design (branching context edits, radix-cursor KV, episode-scoped recurrent-checkpoint rewind) with in-episode memory only: mounted KV is reclaimed at episode end and there is no cross-session memory or multi-tenant evaluation, so it is not the joint context-memory-cache governance the brief targets. It is the closest evidence for G5 (context side), G10 (KV-aware admission) and G11 (rewind of recurrent state, episode-scoped), and leaves the cross-session memory leg and shared-engine setting (G1-G4) open.

## Abstract (original)

> Deep search and long-horizon reasoning unfold as branching trajectories that pursue parallel sub-queries, abandon dead-end detours, and cross-check sibling findings. Yet modern serving engines, harnesses, and RL trainers execute episodes as flat, append-only sequences: stretching a context window leaves failed detours that dilute attention, in-place edits break KV caching and recurrent states, and all-layer cache splicing overwrites hybrid recurrent working memory and triggers hijacking. We introduce Octopus, a co-designed serving runtime, memory manager, and RL framework executing episodes as a GPU-resident DAG over radix cursors (89.6% KV hit rate). Agents coordinate via five primitives: fork shares parent KV prefixes in $O(1)$ with isolated 32K budgets, rewind restores recurrent checkpoints, read_thread mounts sibling KV pages in zero copy, and wait and done synchronize results. Octopus splices sibling KV pages only into full-attention layers under monotonic position offsets while recurrent layers skip mounted spans, retaining 92.2% of full-text answer information and cutting hijacking $21\times$ ($57.9\% \to 2.7\%$) with zero new KV pages. During RL, our packed DAG kernel and DAG-GRPO objective deduplicate shared prefixes via loss masks while keeping mounted KV edges differentiable, cutting rollout-training KL divergence $32\times$ and routing reader gradients into producer KV projections. Trained on Qwen3.5-4B with binary rewards, Octopus self-organizes a commander-worker hierarchy and latent KV mesh, lifting BrowseComp-Plus accuracy under BM25 from 26.0% (32K ReAct) and 32.1% (143K GRPO) to 49.6% (+17.5 pts; 51.2% on OpenResearcher), surpassing 9B context-editing RL (42.5%), matching o3 (49.3%), and outperforming dense-retrieval agents up to $250\times$ larger: Tongyi-DeepResearch (44.5%), DeepSeek-R1 (16.4%), Kimi-K2 (35.4%), GPT-4.1 (36.4%), and Claude 4 Opus (36.8%).

