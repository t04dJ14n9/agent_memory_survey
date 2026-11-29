# Cross-cutting notes — coupling of Context (C), Memory (M), KV cache (K)

Source run: `/research-lit` cross-cutting, 2026-11-28. Sources that answered: arXiv API (12 queries), OpenAlex (3), WebSearch (2), local PDFs. Semantic Scholar 429.
Candidate set: 24 papers, all verified (PASS). 4 leaf shards (sonnet, because the layer-coupling reading needs judgment), all returned; coverage 24/24 (`coverage_complete = true`).
Evidence shards: `.aris/verify-papers/research-lit-evidence/x-shard{1..4}.json`. Layer tags are "explicitly stated in the abstract" only.

## Coupling matrix (abstract-level; plus papers from modules 1–3 that couple layers)

| arXiv | System | Layers | Explicit coupling | What it leaves out (per abstract / my reading) |
|---|---|---|---|---|
| 2611.06956 | Octopus (latent-KV multi-agent RL) | C, M, K | episodes as GPU-resident DAG over radix cursors: fork shares parent KV O(1), rewind restores recurrent checkpoints, read_thread mounts sibling KV pages; KV spliced only into full-attention layers so recurrent "working memory" is not overwritten; DAG-GRPO. 89.6% KV hit; hijacking 57.9%→2.7%; BrowseComp-Plus 49.6% (Qwen3.5-4B) | memory = in-episode recurrent working memory, not cross-session long-term memory; no forgetting/deletion governance |
| 2611.16487 | HeMeR (NeurIPS 2026 Oral per arXiv comment) | M, K | memory-content updates (declarative, procedural, working) trigger reconciliation of only affected KV; unchanged memory KV reused. 83.20% real-world success; step 2.94→1.87 s vs MemRL | embodied agents; no harness context editing; no deletion/governance |
| 2512.18337 | AgentInfer | C, M, K | AgentCompress asynchronously distils/reorganizes agent memory; AgentSAM speculative decoding reuses multi-session semantic memory; AgentSched cache-aware scheduler. >50% fewer ineffective tokens; 1.8–2.5x speedup | abstract does not link memory or context edits to KV state |
| 2609.08566 | BIO-MEMART | M, K | KV blocks as external memory substrate with biometric access control; prefill tokens 18,781.96→28.57 | access control only; no lifecycle beyond retrieval |
| 2603.23516 | MSA (Memory Sparse Attention) | M, K | end-to-end memory model to 100M tokens with KV compression + Memory Parallel; <9% degradation 16K→100M | model architecture, not agent harness |
| 2608.15939 | Aborted but Not Forgotten | C, K | logical rollback of transcript does not compose with retained KV: retained KV alone flips a protected effect in 25/63 cells, attacker tokens absent in all 63; rebuilding cache closes all; reproduces on HF Transformers cache reuse and LangGraph time-travel; transaction-local cache restoration fixes it | — (evidence of a cross-layer consistency gap) |
| 2606.17016 | TokenPilot | C, K | pruning/eviction mutate sequences → prefix mismatch and cache invalidation; ingestion-aware compaction stabilizes prefixes; lifecycle-aware batched eviction. Cost −61%/−56% (isolated), −61%/−87% (continuous) on PinchBench, Claw-Eval | no long-term memory |
| 2607.00151 | SmoothAgent | C, K | context transformations invalidate KV; lookahead programming prepares transformed KV asynchronously; TTFT up to 11.9x lower | no memory |
| 2611.08638 | MORTIS | C, K | compiler analysis of typed prompt components → reorder for prefix reuse; guide retention/eviction/prefetch; 1.99x JCT vs SGLang | limited to typed-function-call frameworks |
| 2611.12304 | Evolving Infra | C, K | agent-aware distributed KV manager uses signals from agent context management; up to 4.1x latency, 14x P95 TTFT vs Dynamo; 256 GB300 | no memory |
| 2611.34147 | Letting models manage own context | C, K | model-driven compaction via context API; KV reuse of unchanged part cuts prefill up to 15%/request | no memory |
| 2608.20397 | Nexus | C, K | compiled tool-schema KV spliced into live context; RoPE drift needs suffix redecode | one model tuple |
| 2602.12108 | StateLM / Pensieve Paradigm | C, M | model trained to use memory tools (pruning, indexing, notes) on its own context; BrowseComp-Plus up to 52% vs ~5% | no KV |
| 2605.30842 | CoMem | C, M | decoupled memory model summarizes asynchronously (k-step-off); 1.4x latency on SWE-Bench-Verified | no KV |
| 2607.08032 | Rate–distortion view of memory compaction (survey) | C, M, K (conceptual) | one retain-vs-discard objective across KV, prompts, architectural state, agent memory; notes repeated agent compaction is almost never measured and no benchmark holds one budget across layers | survey, no system |
| 2610.07782 | Persistent memory in MAS inference | M, K | persistent trace tier costs +0.368 MiB peak KV with no detectable accuracy change | measurement |
| 2607.27773 | ChronoMem | M | memory version control + semantic rollback | no KV (contrast with 2608.15939) |
| 2601.21473 / 2605.06472 / 2608.25523 / 2611.01404 / 2609.06940 / 2606.05711 | ScaleSim, PBKV, TOPAS, robot fleets, Unified AI Gateway, latent-communication survey | K | KV only | — |
| 2603.04428 | Persistent Q4 KV (edge) | K (+ "memory" framing) | KV persisted to disk per agent as "memory below the prompt" | KV only |

From modules 1–3:
- C–K: KVTether, Cache Engineering/AKV, Leyline, HEAR, Contexture, CacheScout (K with harness semantics), Self-GC (cache-aware commit), ReFold (prefix-cache-aware rendering), Context-Folding (KV rollback to branch point), ASTC (reusable KV from soft tokens), PACE (planner-declared retention), MemDecay (orchestrator-supplied regions), Don't Break the Cache, CACHELINT.
- M–K: MemOS (activation memory = KV, cross-type migration), AgentKVShift (KV reuse for retrieved memory units), LiveMem (bounded KV window + intrinsic memory state, state-aware serving), MemT-1.0 (memory-native vs full KV), SMem (cache-by-construction with exact deletion), auditable deletion (Ramesh; K/V rows gated per exchange).
- C–M: AgeMem (LTM + STM tools), MemGPT, ACM (offload to external memory), CAT (workspace with condensed long-term memory), DTOC/agent-controlled forgetting (archive + restore), Scroll (event log + eviction index).

## What the evidence supports (for the cross-cutting section)

1. Pairwise couplings exist and are growing fast in 2026, especially C–K (≥15 systems).
2. Three-layer systems exist but are partial: Octopus (C, M, K; memory = in-episode recurrent working memory under RL), AgentInfer (C, M, K touched but no stated link between memory/context changes and KV state), MemOS (M–K with KV as activation memory, but its KV path is evaluated in HF Transformers with pre-cached memory, not inside a shared serving engine with prefix sharing and harness context edits), HeMeR (M–K for embodied agents).
3. No located paper (as of 2026-11-28) gives one lifecycle and consistency model in which (a) harness context edits, (b) long-term/cross-session memory writes, consolidation and deletion, and (c) engine KV retention/eviction/reuse are governed together, with correctness guarantees across them. Direct evidence that the missing guarantee matters: rollback consistency fails (2608.15939); dead/zombie KV (KVTether); history-dependent cache states (Cache Engineering); memory forgetting is not honored end to end (Bemula 2610.18052) and deletion audits are imperfect (2607.27539); no benchmark holds one budget across layers (2607.08032).
4. Scope of the absence claim: limited to the papers located by these searches (arXiv, OpenAlex, web; Semantic Scholar unavailable), and to open research literature; closed production systems are not covered.

## Full-text checks (2026-11-28, after advisor review) — "described" vs "evaluated"

| System | Memory persists across sessions? | Memory write/delete changes KV? | Harness context edit changes KV? | Source |
|---|---|---|---|---|
| Octopus 2611.06956 | No. Limitations: "mounted KV pages are reclaimed at episode end"; cross-episode memory banks / continual LoRA named as future work | n/a (memory = in-episode recurrent state + KV cursors) | Yes, described and evaluated: fork/rewind/read_thread on KV DAG instead of editing flat context | PDF, Limitations and Future Directions; abstract |
| HeMeR 2611.16487 | Memory is updated across successive decision steps of single-agent embodied tasks; chunks carry persistent IDs | Yes, described and evaluated: chunk-level KV reconciliation for insert / evict / reorder of memory chunks and procedural-adapter switches, RoPE remapping | Not addressed (no harness context-edit model beyond memory context) | PDF §method (DiffS by persistent chunk ID), "Limitation and future work": concurrent multi-agent memory updates vs cached KV consistency not addressed |
| AgentInfer 2512.18337 | AgentSAM reuses cross-session agent memory, but for speculative decoding drafts, not KV | Not described | AgentCompress summarizes context asynchronously; AgentSched is KV-cache-aware scheduling; no described link from compression to KV state beyond reuse of cached prefixes | PDF §AgentCompress, §AgentSched |
| HEAR 2610.06597 | Not addressed | Not addressed | Yes: protocol carries context lifecycles and future-use hints to the engine; evaluated on SCBench, Mooncake trace, BrowseComp-Plus, DeepResearchBench | PDF §1–§5 |
| MemOS 2507.03724 | Yes (plaintext/parameter memory; MemVault) | Described: hot plaintext promoted to activation (KV) memory, under-used KV demoted and archived; evaluated only as KV-injection TTFT in HF Transformers with memory pre-cached on GPU (§6.5) | Not addressed | PDF §activation memory, MemScheduler, §6.5 |
| KVTether 2609.39819 / Cache Engineering 2610.28577 / Leyline 2606.01065 / Contexture 2611.26980 | Not addressed | Not addressed | Yes (core contribution of each) | PDFs |

Rule for SURVEY.md: the "KV/engine: no" columns in the module notes mean "abstract silent"; never count them as negative evidence.

## Correction (2026-11-28, review rounds 1–2) — supersedes the AgentInfer row above

- **AgentInfer 2512.18337 does link context compression to KV**: AgentCompress computes the KV of the reconstructed (summarized) context asynchronously before it takes effect, "to avoid KV (re-)computation cost due to prefix changes" (PDF p.9; summary ≈20 s, 2–3 agent rounds). Its cross-session memory (AgentSAM) is used only for speculative-decoding drafts, not for KV. The row above ("no described link from compression to KV state") is wrong.
- **KEEP 2602.23592 (DAC 2026)** is a missing M–K row: it stores embodied-planning memory as KV inside vLLM (about 2.8K lines, `load_memory`-style interfaces, one A6000 per model), with mixed-granularity memory groups and selective cross-group recomputation; single agent, no deletion semantics, no reported multi-tenant serving.
- **HeMeR 2611.16487** is evaluated on PyTorch + HF Transformers + PEFT (2× RTX A6000), not a shared serving engine.
- **Context Language Models 2609.37725** adds a C–K example: Suffix Cache Reuse co-designed for CLM serving (35% less server-side compute than standard SGLang at matched performance).
- SURVEY.md §4.2 and §4.4 carry the corrected versions.

## Correction 2026-11-29 — full-text audit of 16 abstract-only papers

Reports: `review-stage/fulltext-audit-2026-11-29/w1.md`–`w4.md` (six fixed questions per paper, verbatim quotes checked against the PDF text). None falsifies Claim 1 or Claim 2. Changes carried into SURVEY.md:
- K→M row: Bemula (2610.18052) measures no KV state and names caches out of scope; it is M-layer evidence only.
- Evolving Infra (2611.12304) is the strongest C–K system: harness branch IDs and router-inferred compaction versions drive KV eviction priority in a shared, concurrent SGLang-based cluster on agent workloads; no memory store, replaced history evicted first rather than purged. Added to Claim 1's "closest".
- SMem (2609.32395) is the closest to Claim 2: exact, by-construction removal of every memory row derived from a deleted block, but only where context store and cache are one object, in a from-scratch architecture; no transcript, no separate store. CLM's Suffix Cache Reuse keeps stale suffix KV by design.
- D2 reworded: no propagation across all three layers; pairwise C→K propagation exists (MORTIS KV-band demotion, Evolving Infra eviction priority).
- D4: PACE's 93% → 64% is its retention-only ablation; full PACE holds 97–100%.
- Self-GC and CWL price the provider prefix-cache break but operate above the KV layer; CWL keeps no recoverable archive.
- LiveMem and MemT-1.0 keep memory state separate from KV and per stream/trajectory; MSA (QA/needle only) relabelled `[contrast]` and moved to KV-as-memory; BIO-MEMART is multi-user access control over KV blocks.
- HeMeR's 2.94 s → 1.87 s is the real-world setting only (ALFWorld 0.90 → 0.18 s, Habitat 2.68 → 1.82 s).

## Correction 2026-11-29 (second pass) — the remaining 15 §4 papers

Reports: `review-stage/fulltext-audit-2026-11-29/w5.md`–`w8.md`. None falsifies Claim 1 or Claim 2. Every paper §4 cites by id is now read in full.
- TraceLab (2606.30560): the "median ≈132K, 79% > 64K" figures are Penelope's analysis of TraceLab release v0.0.2; the 15.6K shared prefix is from Trace Commons. TraceLab itself reports a 95.7% token-weighted hit rate (provider-reported) with 5.3x prefill amplification, so it is not evidence of *low* reuse.
- Beyond Token Savings (2609.32961): the 20–80% slowdown is Qwen on Terminal-Bench, with prefix caching disabled; the paper attributes it to extra calls and summarization. Not cache-state evidence; cost is estimated under an assumed discount.
- Plans Fade Fast (2606.22953): the 22.0% policy is a recency-only window (system prompt + four recent messages), descriptive, "cannot be attributed to plan removal".
- 2610.07782: cost is measured (CI excludes zero); the benefit is unresolved. Its three "memory tiers" are measured, not governed.
- HeMeR's MemRL baseline is HeMeR's own text-memory reimplementation (word-overlap retrieval).
- Closest serving-side characterizations: AgentSysBench (KV size, eviction, compaction cost in SGLang and production traces; no task quality) and SmoothAgent (harness-to-engine lookahead in shared SGLang; no memory layer).
- Venues from the PDFs: EPIC ICML 2025; SmoothAgent PVLDB 20 (template header); Plans Fade Fast COLM 2026 workshop; 2610.07782 MLSys workshop at NeurIPS 2026. Nexus is single-author.
