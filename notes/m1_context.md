# Module 1 notes — Agent context management

Source run: `/research-lit` 2026-11-28. Sources that answered: arXiv API (19 queries), OpenAlex (4 queries), WebSearch (3 queries). Semantic Scholar: 429 (unavailable). Local library: empty.
Candidate set: 45 papers, all `verified (via arxiv)` by `verify_papers.py` (PASS). Evidence shards: `.aris/verify-papers/research-lit-evidence/m1-shard{1..8}.json`.
Extraction: 8 `aris-fanout-leaf` shards (haiku), abstract-only. Shard 8 did not return (session restart); its 5 papers were processed by the executor's one sequential fallback from the same evidence file. Numbers below are as the leaf copied them from the abstract; re-check against the abstract text in `.aris/tmp/lit/m1.json` before citing.
Venue notes are from OpenAlex metadata or the arXiv comment field; treat as "listed as", not checked against proceedings.

## Extraction (abstract-level)

| arXiv | Short name | Mechanism | Setting | Key abstract result | Cache mention |
|---|---|---|---|---|---|
| 2310.08560 | MemGPT | OS-style virtual context; memory tiers; interrupts | doc analysis, multi-session chat | qualitative only | no |
| 2311.04934 | Prompt Cache (MLSys 2024 per arXiv comment) | precomputed attention states of prompt modules, schema for positions | not agent-specific (contrast) | TTFT 8x GPU, 60x CPU | yes |
| 2405.15793 | SWE-agent | agent-computer interface | SWE-bench, HumanEvalFix | pass@1 12.5% / 87.7% | no |
| 2505.06120 | Lost in multi-turn conversation (ICLR 2026 per web) | simulation study | multi-turn chat, not agent (contrast) | avg drop 39% across six tasks; models "get lost and do not recover" | no |
| 2506.15841 | MEM1 | RL: constant-size internal state updated each turn, consolidating memory and reasoning, discarding the rest | multi-hop QA, web QA, web shopping | MEM1-7B 3.5x performance, 3.7x less memory vs Qwen2.5-14B-Instruct on 16-objective multi-hop QA | no |
| 2508.21433 | Complexity Trap (NeurIPS 2025 per web) | observation masking vs LLM summarization; hybrid | SWE-agent on SWE-bench Verified, 5 configs; OpenHands | masking halves cost vs raw agent, matches summarization solve rate; hybrid −7%/−11% cost | no |
| 2509.13313 | ReSum | periodic external summarization tool; ReSum-GRPO advantage broadcasting over segments | web search agents | +4.5% over ReAct training-free; +8.2% more with ReSum-GRPO | no |
| 2510.00615 | ACON (ICML 2026 per OpenAlex) | compresses observations and history; optimizes compression guidelines in natural language from failure analysis; distils compressor | AppWorld, OfficeBench, multi-objective QA | peak tokens −26–54%; up to 46% gain for smaller LMs | no |
| 2510.04618 | ACE (ICLR 2026 per OpenAlex) | evolving playbook: generation, reflection, curation; incremental updates against brevity bias and context collapse | AppWorld, finance | +10.6% agents, +8.6% finance | no |
| 2510.06727 | SUPO | periodic LLM summaries of tool-use history, trained end to end with RL | function calling, search | success up at same or lower working context | no |
| 2510.08276 | DeepMiner (dynamic context window) | sliding window without external summarizer, RL | BrowseComp etc. | 33.5% BrowseComp-en; ~100 turns in 32k | no |
| 2510.11967 | Context-Folding / FoldGRPO (ICML 2026 per OpenAlex) | branch into sub-trajectory, fold to summary; RL with process rewards | Deep Research, SWE | matches/beats ReAct with 10x smaller active context; beats summarization-based | no |
| 2510.24699 | AgentFold | learned per-step folding: granular condensation or deep consolidation of sub-tasks (SFT) | BrowseComp, BrowseComp-ZH | 36.2% / 47.3% (30B-A3B) | no |
| 2511.22729 | Context window overflow | memory pointers replace raw tool data | materials-science workflow | ~7x fewer tokens | no |
| 2512.16970 | PAACE | plan-aware next-k-task relevance compression; distilled compressor | AppWorld, OfficeBench, multi-hop QA | PAACE-FT keeps 97% of teacher at >10x lower inference cost | no |
| 2512.22087 | CAT / SWE-Compressor | context maintenance as a callable tool; workspace = stable task semantics + condensed long-term memory + high-fidelity short-term turns; trajectory-level supervision | SWE-Bench-Verified | 57.6% solved | no |
| 2512.22733 | FoldAct | separate losses for summary vs action tokens; consistency loss; selective segment training | search agents | 5.19x training speedup | no |
| 2601.06007 | Don't Break the Cache | compares provider prompt-caching strategies (full context, system-only, excluding dynamic tool results) | DeepResearch Bench, 500+ sessions | API cost -41–80%, TTFT +13–31%; naive full-context caching can raise latency | yes |
| 2601.07190 | Focus / Active Context Compression | agent decides when to consolidate into a Knowledge block and prune history | SWE-bench Lite (N=5) | 22.7% token reduction at same accuracy | no |
| 2601.10758 | External threats become user context | controlled study of artifact relocation | AgentDojo | GPT-4o Travel malicious adoption 27.8% → 95.6% | no |
| 2601.12030 | ARC | reflection-driven active revision of the working context | BrowseComp-ZH | up to +11% abs (Qwen2.5-32B) | no |
| 2602.07962 | LOCA-bench | controls environment state to grow context with fixed task semantics ("context rot") | benchmark | performance degrades with context growth; context management helps | no |
| 2603.27490 | AgentSwing | parallel context-managed branches + lookahead routing at trigger points | web agents | matches/exceeds static methods with up to 3x fewer turns | no |
| 2604.01664 | ContextBudget / BACM-RL | budget-constrained sequential decision: when and how much to compress; curriculum RL | multi-objective QA, web browsing | >1.6x over baselines in high-complexity settings | no |
| 2604.04979 | Squeez | LoRA-tuned 2B model returns smallest verbatim evidence block of a tool output | SWE-bench interactions | 0.86 recall, 0.80 F1, removes 92% of input tokens | no |
| 2605.19932 | PEEK | constant-size "context map" cached in prompt; Distiller, Cartographer, Evictor | recurring-context agents incl. Codex | +6.3–34.0% vs baselines; 1.7–5.8x lower cost than ACE | app-level cache only |
| 2605.30785 | AdaCoM | external RL-trained context manager for a frozen agent | web search / deep research | qualitative; fidelity–reliability trade-off | no |
| 2606.00408 | Masking stale observations | sweep 4B–284B backbones × 3 retrievers | search agents | gain follows asymmetric inverted-U; masking removes observations the model stopped attending to | no |
| 2606.11213 | Beyond Compaction / CWL | agent annotates typed, dependency-linked episodes; deterministic LLM-free priority eviction | long sessions | 89 sequential tasks over 80M tokens, no measurable accuracy loss | no |
| 2606.20047 | PACMS | submodular selection over pooled memory entries, turns, tool outputs at prompt assembly (abstract truncated) | conversational / tool agents | none stated | no |
| 2606.22953 | Plans Fade Fast | replay pairing of hidden states with/without plan exchange | ALFWorld, Llama-3.1-70B/8B | success 56.7% full history vs 22.0% naive eviction; re-surfacing the plan does not recover | no |
| 2607.00692 | Self-GC | context objects (user turns, tool spans, skill state) indexed; side-channel planner proposes fold/mask/prune; recoverable sidecars, safe commit boundaries, cache-aware commit | 33-session Hard Set; 332-session production suite; online | prunes 43.95% prefix tokens with 84.85% continuations unaffected; production input tokens −10–15% | yes ("cache-aware commit") |
| 2607.23809 | ACM | context-editing tools; offload to external memory, query on demand; post-training demos | search, coding | qualitative | no |
| 2608.21690 | Scroll / Context as an Environment | append-only Event Log + persistent Python kernel; only printed projections enter view; recoverable eviction index | LongMemEval_S, BEAM_10M, LOCA_256K | 94.8% / 73.1% / 86.7% | no |
| 2609.26121 | DTOC | full tool outputs to external memory, placeholders in context, on-demand restore (reversible) | DeepSWE | input tokens −10.3/−12.7%; solve rate 2.5x/1.5x | no |
| 2609.32961 | Beyond Token Savings | ~35,000 runs varying what/when/how-much to compress | SWE-bench Verified, Terminal-Bench | 1/3 tokens can take 20–80% longer; fewer tokens ≠ faster/cheaper | no |
| 2609.34649 | ContextEvo | learns context policy from trajectories by reconstructing model-visible context at decision points | Pi-agent harness, 3 benchmarks | comparable/better than Codex, OpenCode, OpenClaw; no numbers | no |
| 2609.37590 | FOCUS | training-free causal decision-preservation over interaction units | API/tool, QA, web, dialogue | peak context −48%, dependency −73%, success +8.9 pts | no |
| 2610.07863 | ReFold | training-free reversible rendering layer: stubs for already-shown content, finished turns folded to one line; chunked re-rendering rewrites the cached prefix only every few steps | 5 long-horizon benchmarks | tokens −2.5x, KV memory per session halved; up to 1.7x faster, 3.4x cheaper under concurrent serving | yes (prefix-cache invalidation, KV memory) |
| 2610.20633 | Context injection reliability | 400-step ledger task; re-injected own answers; irrelevant-block insertion | Qwen3-8B | irrelevant block makes counter fail in 20/20 seeds; corrupted value persists; exact external state reminder fixes it | no |
| 2610.26836 | Same Simulation, Different Evidence | read report via section index vs in-context | PHREEQC tool use | GPT-5.1/5.2 lose 11.3/7.9 pts via retrieval | no |
| 2610.34817 | Silent and Costly / CACHELINT | study of 120 prompt-caching PRs in 10 agent systems; linter | open-source agents | 0.71 P / 0.78 R; 32 mis-integrations in 571 projects; 18 upstream fixes | yes |
| 2610.41291 | ASTC | training-free: hybrid GDN-attention recurrent state identifies absorbed info → soft tokens; exact values kept as hard tokens; reusable KV | long-horizon agents | up to 59.84% fewer attention pairs | yes ("reusable KV caches") |
| 2611.06500 | Coca-Cola latent compression | tool observations → latent tokens; action-preserving training | web-search agents | tokens −70.01–89.24%, runtime −24.45–55.97% | no |
| 2611.16627 | Folio | three linked levels (turn note, event manifest, source records); programmatic multi-resolution folding with recoverable handles; trigger prices retained budget | 75 LOCA-bench tasks | 66 solved vs 54 (model-written compaction) and 49–59 (Claude Code, Codex, SoL-Pi); 2.4x cheaper | mentions cache-aware triggers of others |

## Coverage receipt

planned shards m1-shard1..8; completed by leaf: 1–7; shard 8 via sequential fallback. Planned units 45; covered 45; uncovered 0; coverage_complete = true.
