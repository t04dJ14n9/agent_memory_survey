# Module 3 notes — Agent-specific KV-cache reuse

## Named systems (PDF read in part)

- **KVTether 2609.39819** (Fu et al., cs.OS). Problem: harness ↔ serving "semantic gap": the harness mutates context (compaction, tool execution, subagents), so message KV becomes live, dead, or live-but-idle, but storage layers (MoonCake Store, LMCache) see only pages/prefixes/access events. Measured on two production traces from a cloud provider plus one agent benchmark: zombie KV up to 36.3% of LMCache capacity; 71.0–95.0% of LRU evictions are "wrong-direction"; realized hit ratio 28.1% (LMCache) / 39.8% (MORI) vs 82.8% theoretical max; prefill = 37.6% / 34.6% of execution time. Method: trace semantic primitives in harnesses → message-level lifecycle → KV-level lifecycle states (paper's state names: Active, Suspended, Discarded; abstract wording: engaged / discarded / temporarily unused) → state-prioritized management (reclaim discarded first, then preserve suspended). Result (abstract): latency reduced by UP TO 26.3% vs LMCache and 17.4% vs MORI (body: averages 16.5% / 12.4%); estimated task cost −40.0% / −33.2% on average.
- **Penelope 2611.00391** ("Rethinking KV Cache Eviction for Agentic LLM Serving", Fan et al., cs.DC). vLLM evicts a request's blocks from the tail, SGLang removes radix-tree leaves → keeps prefix, drops the most expensive-to-recompute tokens. Agent traces: TraceLab coding-agent median request ≈132K input tokens, 79% >64K; Claude Code sessions share ≈15.6K-token prefix. Evicting 30% from position 2K instead of the end speeds the next request 1.14x at 8K, 2.93x at 128K (Qwen3-8B, H100). Method: preserve shared prefix, evict head of the remaining history, keep cached suffix, recompute gaps; unified GPU–CPU two-tier. Result (abstract): mean TTFT −60%, JCT −37% (GPU-only); −76% / −60% (GPU-CPU), vs SGLang, real agent traces, Qwen3 3 sizes. Builds on Pensieve (multi-turn chat, head eviction) and AsymCache.
- **Cache Engineering / AKV 2610.28577** (Fu, Wang et al., THU-NICS). Agent directly edits its active KV cache: append, drop (exclude from future attention), repos (RoPE re-rotation of retained keys, decoupling position index from logical index) — no trajectory rewrite, no re-prefill. History dependence: same tokens → different KV under different op sequences, so prefix matching is insufficient; AKV = stateless API + extended radix tree + drop-aware eviction + segment-batch attention; restores evicted states within one prefill. Motivation (GPT-OSS-120B, 100 BrowseComp-Plus tasks): trim-based context engineering costs 1.85x full context; summary (48k threshold) −7% cost but −5 pts accuracy. Policy: tool-response rolling drop (keep reasoning + recent tool responses). Result: +1.7 pts avg score, −27.7% cost vs threshold summarization; AKV up to 1.2x throughput, 1.5x P95 latency; recursive self-improvement of policies −7.1% cost. Notes that retained cache may still carry information from dropped history.
- **AgentKVShift 2607.21604** (Pandey et al.). Agentic memory systems (e.g., A-MEM) re-encode retrieved structured memory units every retrieval → prefill dominates. RAG-oriented selective recompute (CacheBlend, ProphetKV) degrades on structured memories. Insight: per-memory KV reuse residual = shared memory-level offset + small token-wise fluctuations; estimate offset from a probe set and correct all reused tokens. Benchmarks: LoCoMo and AMA-Bench (AMem agentic memory, Qwen3-32B). Result (abstract): near full-recompute quality at 10–30% refresh; prior methods need 45–55%; prefill 2–3.5x over no reuse (A100); composes with 2-/4-bit KV quantization (>2x F1 of prior reuse methods).
- **Continuum 2511.02230** (KV cache time-to-live; v4 retitled CacheTTL per web). Engines evict finished requests' KV when others wait, which breaks agentic tool pauses. Pins KV in GPU for a TTL set from reload cost and eviction-induced queueing delay; auto-evicts on expiry (robust to tool-duration variance); program-level FCFS. vLLM. SWE-Bench, BFCL, OpenHands with Llama-3.1 8B/70B, Gemma-3 12B, GLM-4.5 355B: abstract: average job completion time improved by over 8x. Caveat from the body (enrichment check): 8.18x is for the real SWE-agent run on the authors' internal H100 testbed; emulated workloads show 1.12x–3.66x delay reduction. Cite as 'up to'/qualified.

Search record (Module 3 `/research-lit`): arXiv API 30 queries; OpenAlex 3; WebSearch 1; local PDFs (5 named/related); Semantic Scholar 429. 50 candidates verified (PASS).

## Harness–engine co-design (counterexamples to an unqualified "no integration" claim; abstracts read)

- **HEAR 2610.06597**: bidirectional Harness–Engine Pairing protocol; harness sends workflow intent / context lifecycles, engine returns KV-cache state, pressure, capabilities; policies separated from protocol semantics. 1.61x batch speedup, median TTFT 2.23x lower on SCBench; 1.23x / 2.45x end-to-end on BrowseComp-Plus / DeepResearchBench. (Correction after PDF check: Mooncake is a benchmark/production trace used in HEAR's evaluation, not HEAR's substrate.)
- **Leyline 2606.01065**: serving-side KV "directive" 4-tuple so a harness policy can remove/replace a cached span without re-prefilling the suffix; in-place splice or prefix-trimmed re-prefill (for semantic forgetting); closed-form RoPE rotation correction per architecture. Notes production harnesses re-prefill on every edit.
- **Contexture 2611.26980**: separates harness's full history from the model's execution context; supersession analysis by originating tool operation marks 64% of final-history tokens as removal candidates; uses global KV pressure and prefix residency to decide when eviction is worth losing cached compute. Throughput under SLO +20–73% over no eviction, harness compaction, AgentDiet, Continuum.
- **CacheScout 2608.14624** ("Learning Agent Execution for KV-Cache Management in Agentic Serving"): learns agent execution transitions online to guide eviction and prefetch in multi-agent serving on vLLM; hit rate +10–18 pts, TTFT −18–45%, throughput up to +57%.

Implication for the cross-cutting section: by late 2026 there IS active harness↔engine co-design for *context* ↔ *KV* (KVTether, Cache Engineering/AKV, Leyline, HEAR, Contexture, CacheScout, Self-GC cache-aware commit, ReFold). What none of these covers (to be checked in the cross-cutting run): long-term / cross-session *memory* as a first-class participant (memory writes, consolidation, deletion propagating to KV), and a shared lifecycle/consistency model across the three layers. MemOS covers memory↔KV types but not serving-engine prefix sharing or harness context editing.

## Extraction (abstract-level)

| arXiv | Short name | Reuse type | Signal | Engine | Agent-specific | Key abstract result |
|---|---|---|---|---|---|---|
| 2403.19708 | CachedAttention / AttentionStore | cross-turn retention, tiering | scheduler hints; decoupled positional encoding for truncation | n/s | no (multi-turn chat; contrast) | TTFT up to −87%; prefill throughput 7.8x; cost −70% |
| 2502.13965 | Autellix | scheduling | program-level call history | vs vLLM | yes | program throughput 4–15x at same latency |
| 2512.17910 | aLoRA cross-model reuse (seed) | prefix, cross-model | adapter activation state; base-aligned hashing | vLLM | partly (multi-adapter pipelines) | latency up to 58x lower; TTFT >100x |
| 2606.00866 | MORI | retention, tiering, eviction | relative idleness = time in tool calls | n/s | yes | +64% throughput, −72% p90 TTFT vs best offloading baseline (coding-agent traces) |
| 2608.15127 | AgentSysBench | characterization | — | n/s | yes | task-aware serving −29–40% latency; state offloading 4.6x less memory; tool-result caching removes 35.2% redundant searches |
| 2610.41508 | HiState | prefix (hybrid models), tiering | stale-trajectory detection; checkpoint interval control | vLLM | yes | p99 TTFT up to 5.73x vs vLLM-Marconi, 5.44x vs SGLang-HiCache |
| 2312.05516 | Pensieve | cross-turn retention, GPU/CPU tiering; multi-token attention over non-contiguous cache | conversation continuity | vs vLLM, TRT-LLM | no (multi-turn chat; contrast) | 1.14–3.0x throughput |
| 2409.15355 | Block-Attention | non-prefix (independent blocks + position re-encoding + fine-tuning) | passage boundaries | n/s | no (RAG; contrast) | TTFT −98.7% at 32K |
| 2510.12872 | KVCOMM (NeurIPS 2025 per OpenAlex) | cross-agent, non-prefix offset alignment via anchor pool of observed deviations | anchors | n/s | yes (multi-agent) | >70% reuse; up to 7.8x speedup; TTFT ~430→~55 ms (5 agents) |
| 2604.03270 | Knowledge Packs | precomputed KV injection of knowledge text | causal-mask equivalence | n/s | no (RAG contrast) | zero divergence on 700 Qs with correct chat template; wrong template −6–7 pp |
| 2607.20495 | Workload-aware MAS caching | eviction of cached intermediate results (response-level) | recompute cost, DAG dependency count, invocation frequency | n/s | yes | latency −64.7% vs uncached, −31.1% vs next-best |
| 2610.06597 | HEAR | harness↔engine protocol | workflow intent + engine KV state | n/s (Mooncake = eval trace) | yes | see harness–engine section |
| 2611.13412 | Bursts That Outlast Themselves | prefix cache metastability analysis; KV budgeter | resident KV demand vs pool | vLLM, SGLang | yes (SWE-bench agent traces) | degraded regime ~10% hit ratio, ~half throughput, backlog for 70 min; budgeter prevented failure in all runs |
| 2402.01869 | InferCept | cross-turn retention at interception | interception events (tool/env/agent calls) | n/s | yes | recompute was 37–40% of forwarding time; throughput 1.6–2x |
| 2411.02820 | DroidSpeak | cross-model prefix KV, selective layer recompute | n/s | n/s | partly (compound/multi-LLM) | up to 4x throughput, 3.1x faster prefill |
| 2511.02230 | Continuum | retention TTL, eviction, scheduling | tool-call pauses, reload cost, queueing delay | vLLM (body) | yes | JCT >8x better |
| 2604.24971 | PolyKV | one compressed KV shared by N agents (int8 K, 3-bit V) | none | HF DynamicCache | partly | 15 agents × 4K: 19.8 GB → 0.45 GB; +0.57% perplexity |
| 2608.14624 | CacheScout | prefix, eviction, prefetch | learned agent execution transitions | vLLM | yes | hit rate +10–18 pts; TTFT −18–45%; throughput +57% |
| 2610.28577 | Cache Engineering / AKV | agent-issued drop/repos; stateful reuse/restoration | agent ops | AKV (own) | yes | +1.7 pts, −27.7% cost vs summarization; 1.2x throughput |

## Cross-cutting candidates (abstracts read, arXiv API)

- **Letting Models Manage Their Own Context 2611.34147**: model-driven compaction via a context API in NVIDIA's open-source harness, 8K–512K budgets; GPT 6.1 21%→56% at 32K on OfficeQA Pro v2; Kimi up to 41% fewer input tokens; models differ in timing/aggressiveness; inference engines can make model-driven edits cheaper by reusing KV of the unchanged part.
- **Evolving Infra 2611.12304**: agent-adaptive PD-disaggregated serving; agent-aware distributed KV manager guided by signals from agent context management; GLM-5.2, Kimi K2.6, up to 256 GB300.
- **Persistent memory in MAS inference 2610.07782**: three-tier agent architecture; decomposition cuts peak KV working set 14.3 MiB vs 35.5/35.3 MiB; persistent trace tier costs +0.368 MiB peak cache with no detectable accuracy change (+0.015, CI [−0.011, +0.046]); argues single-question benchmarks cannot show memory benefit.
- **StateLM / Pensieve Paradigm 2602.12108**: foundation models trained to manage their own state with memory tools (context pruning, document indexing, note-taking).
- **Persistent Q4 KV for edge multi-agent 2603.04428**: per-agent KV persisted to disk in 4-bit, reloaded directly into attention; Apple M4 Pro, 10.2 GB budget fits only 3 agents at 8K FP16; re-prefill 15.7 s per agent at 4K without persistence; "agent memory below the prompt".

| arXiv | Short name | Reuse type | Signal | Engine | Agent-specific | Key abstract result |
|---|---|---|---|---|---|---|
| 2312.07104 | SGLang (RadixAttention) | prefix (radix tree) | n/s | SGLang | partly (agent control among workloads) | up to 6.4x throughput |
| 2410.15332 | EPIC | position-independent caching (LegoLink vs attention sink) | content immutability | n/s | no (few-shot/RAG; contrast) | TTFT up to 8x; throughput 7x |
| 2510.18586 | TokenCake | offload idle KV during function calls; spatial partitioning | function-call timing; agent graph + runtime priority | vs vLLM | yes | latency up to −47.06%; GPU util +16.9 pts |
| 2604.16682 | KAIROS | scheduling (power) | agent context growth/progress | n/s | yes | power −27% avg (up to 39.8%) |
| 2607.21604 | AgentKVShift | non-prefix reuse of retrieved memory units with residual correction | probe-estimated offset | n/s | yes | see named-system section |
| 2610.18014 | LatentRemedy | cross-agent non-prefix reuse + task-conditioned latent tokens (MLP, distilled) | target prefix hidden state | n/s | yes | naive reuse under conflicting tasks drops up to 90%; no numbers for method |
| 2611.26980 | Contexture | runtime context eviction | tool supersession + KV pressure + prefix residency | vs LMCache | yes | SLO throughput +20–73%; accuracy mean +1.4, worst −3.7 pts |
| 2405.16444 | CacheBlend (seed) | non-prefix reuse + selective recompute of a token subset; pipelined with KV loading | n/s in abstract | LMCache (code) | no (RAG contrast) | TTFT 2.2–3.3x; throughput 2.8–5x |
| 2502.16002 | KVLink | independent doc KV + positional readjust + trainable link tokens | retrieval | n/s | no (RAG contrast) | TTFT up to −96%; +4% QA |
| 2602.01053 | LRAgent (ICML 2026 per OpenAlex) | cross-agent multi-LoRA: shared base cache + low-rank adapter cache; Flash-LoRA-Attention | structural | n/s | yes | near fully-shared throughput, near non-shared accuracy (no numbers) |
| 2606.01065 | Leyline | KV directives: splice / prefix-trimmed re-prefill with RoPE correction | harness edit directive | n/s | yes | replay cache-hit +11.2 pp; latency −241 ms; solve rate +14.3 pp on debug-gym |
| 2609.32278 | RR-Evict | round-robin tail-chunk eviction across idle agent trajectories | idle-agent state | SGLang | yes | P99 TTFT −75.4% vs LRU |
| 2611.00391 | Penelope | head-of-history eviction after shared prefix; suffix kept; GPU–CPU | sequence position | SGLang | yes | TTFT −60% / −76% |
| 2405.19888 | Parrot (OSDI 2024) | Semantic Variables expose app data flow across requests | app data flow | n/s | partly | up to order-of-magnitude |
| 2506.14852 | Agentic Plan Caching | test-time plan-template cache (response-level, not KV) | keyword match | n/s | yes | cost −50.31%, latency −27.28% |
| 2602.13692 | ThunderAgent (ICML 2026 per OpenAlex) | LLM Program abstraction (KV + system state + tool assets); program-aware scheduler | workflow knowledge | n/s | yes | 1.5–3.6x serving throughput; 1.8–3.9x RL rollout |
| 2606.30560 | TraceLab | ~4,300 coding-agent sessions (Claude Code, Codex): ~350K LLM steps, ~430K tool calls | — | — | yes | "high but imperfect prefix cache hit rates"; heavy-tailed tool calls |
| 2609.32395 | SMem (seed) | block-local encoding + cross-attention reader: cache by construction, exact block deletion | block indices | n/s | no (architecture) | deletion 8.5x–452x faster than suffix recompute; perplexity −4.7%..+2.8% |
| 2611.08902 | Renewal law for prefix-cache collapse | analysis + session cap | active session count | 2 engines | yes | 200-session burst → zero hits in 30/30 runs; cap prevents trap 30/30 |
| 2406.00059 | Conveyor | tool partial execution during decoding | tool-developer hints | n/s | partly | completion latency −38.8% |
| 2507.07400 | KVFlow (NeurIPS 2025 per OpenAlex) | workflow-aware eviction (steps-to-execution) + CPU→GPU prefetch | Agent Step Graph | vs SGLang HiCache | yes | 1.83x / 2.19x speedup |
| 2603.04428 | Persistent Q4 KV (edge) | per-agent Q4 KV on disk, direct reload; cross-phase injection | memory budget | n/s | yes | TTFT up to 136x vs re-prefill; 4x more agent contexts |
| 2607.10582 | MemDecay | region-aware eviction: per-region priority and decay, pinning | orchestrator-supplied region + attention | n/s | yes | system-token half-life 148–189 vs scratchpad 14–16 steps |
| 2609.34060 | KVCMAS | low-rank cross-agent cache corrections chained along workflow | workflow order | n/s | yes | TTFT 2.0x vs no sharing; peak memory 3.7x lower vs prior correction |
| 2611.09715 | Intent-Aware Caching | learned continuation/inter-turn delay by intent | intent class | n/s | no (chat contrast) | hit 34.6% vs 12.2% LRU |
| 2407.00079 | Mooncake | KVCache-centric disaggregation, CPU/DRAM/SSD pool | SLO/load | n/s | no (general) | +75% requests for Kimi |
| 2510.09665 | LMCache | KV layer across vLLM/SGLang, tiers, network | prefix match | vLLM, SGLang | no (general) | up to 15x throughput; context truncation halves prefix hit ratio |
| 2604.03143 | TokenDance | collective KV sharing for All-Gather rounds; diff-aware storage vs master copy | round structure | vs vLLM | yes | 11–17x compression; 2.7x more agents under SLO |
| 2607.19214 | Keepalive economics | client-side prefix replay during pauses vs provider TTL | idle gap vs TTL/pricing | providers | yes | post-pause cost up to 12.5x lower; ~4 min ping at 5-min TTL |
| 2609.39819 | KVTether | see named-system section | harness lifecycle | n/s | yes | −26.3% / −17.4% latency |
| 2611.10240 | PACE | plan-aware retention + bounded positions (<8K rotary distance) | planner-declared future reads | n/s | yes | 97% tests at 100K vs H2O 42%, SnapKV 3% (2,048-token budget) |

## Coverage receipt

planned shards m3-shard1..8, all returned by leaf (haiku). Planned units 50; covered 50; uncovered 0; coverage_complete = true.
