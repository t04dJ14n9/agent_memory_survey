# Module 2 notes — Agent memory management

Source run: `/research-lit` 2026-11-28. Sources that answered: arXiv API (36 queries), OpenAlex (4 queries), WebSearch (2 queries), local PDFs (MemGPT only relevant). Semantic Scholar: 429.
Candidate set: 53 papers (incl. 7 seeded from `native_memory`), all `verified (via arxiv)` (PASS). Evidence shards: `.aris/verify-papers/research-lit-evidence/m2-shard{1..8}.json`.
Numbers in the extraction table are leaf copies of abstract text; re-check against `.aris/tmp/lit/m2.json` before citing.

## Detail reading (PDF)

- **MemOS 2507.03724** ("MemOS: A Memory OS for AI System"). Three memory types under one abstraction, the MemCube (content + metadata: provenance, versioning, governance attributes): plaintext memory, activation memory (KV-cache as the central structure, plus hidden states), parameter memory (weights/adapters). MemScheduler chooses the type per task: stable, frequently accessed content → activation memory (KV caching, to cut prefill); abstract reusable rules → parameter memory; session-specific facts → plaintext in the prompt. Cross-type migration: plaintext recalled across sessions can be promoted to KV; under-used KV entries downgraded to plaintext and archived. Lifecycle states, MemVault cold storage. §6.5 KV evaluation: memory "already preprocessed and cached on GPU in KV format", HuggingFace transformers, single H800, contexts 583/2773/6064 tokens, compares prompt injection vs KV injection (TTFT). So: MemOS is the closest existing attempt at memory↔KV unification, but it is evaluated outside a serving engine (no prefix-cache sharing across requests, no eviction under memory pressure, no interaction with agent-side context editing). This is the main counterexample the cross-cutting section must scope around.
- **AgeMem 2601.01885** (ACL 2026 long per ACL Anthology, via web). Puts LTM and STM in the agent policy as tools: ADD / UPDATE / DELETE on LTM; RETRIEVE (LTM→context), SUMMARY, FILTER on STM (the context). Three-stage progressive RL with step-wise GRPO. Joint memory+context control at the text level; no KV/inference-engine interface.
- **Mem0 2504.19413**. Extraction phase + update phase with LLM-chosen ADD / UPDATE / DELETE / NOOP against retrieved similar memories; graph variant Mem0g. On LOCOMO: 26% relative LLM-as-a-Judge gain over OpenAI memory; 91% lower p95 latency and >90% token-cost saving vs full context.
- **A-MEM 2502.12110** (NeurIPS 2025 per OpenAlex). Zettelkasten-style notes with links and memory evolution (to read from extraction).
- **"Are We Ready For An Agent-Native Memory System?" 2606.24775**. Decomposes agent memory into four modules (representation/storage, extraction, retrieval/routing, maintenance); evaluates 12 memory systems + 2 baselines on 5 workloads / 11 datasets; no single architecture dominates; localized maintenance cheaper than global reorganization. Frames memory as a data-management system; nothing about KV/serving.
- **MemGPT 2310.08560** (from Module 1): main context = system instructions + working context + FIFO queue; recall storage and archival storage outside; queue manager issues a "memory pressure" warning at ~70% of the window and flushes at 100%.

## Extraction (abstract-level)

(filled from leaf shards below)

| arXiv | Short name | Form | Ops | Learned | Setting | Key abstract result | KV/engine |
|---|---|---|---|---|---|---|---|
| 2305.16291 | Voyager | skill library of executable code | store, retrieve, cross-session | training-free (GPT-4) | Minecraft | 3.3x items, 15.3x faster milestones | no |
| 2502.12110 | A-MEM (NeurIPS 2025 per OpenAlex) | Zettelkasten notes with links; memory evolution updates old notes | store, retrieve, update | prompting | tool-using agents | no numbers in abstract | no |
| 2507.05257 | MemoryAgentBench (ICLR 2026 per OpenAlex) | benchmark: retrieval, test-time learning, long-range understanding, selective forgetting | benchmark | n/a | incremental multi-turn | current methods fall short on all four | no |
| 2512.18950 | Hierarchical procedural memory (Bayesian) | procedures with Bayesian reliability, contrastive refinement; frozen LLM | store, update, distill | training-free | ALFWorld, WebShop, TravelPlanner, InterCodeSQL | 78.1% avg; 2851 trajectories → 187 procedures | no |
| 2603.04443 | AMV-L | utility-scored lifecycle tiers (promote/demote/evict); bounded tier-aware retrieval | lifecycle, evict | heuristic | long-running agents, full-stack serving | vs TTL: 3.1x throughput, p99 latency 4.4x lower | serving system (memory store, not KV) |
| 2607.26760 | Metis (seed) | native memory state, memory attention, gradient-free forward-pass updates | store, update | mid-training | foundation model | no numbers | no |
| 2610.18052 | Bemula (seed) | forgetting benchmark: 135 forget requests, 1,742 questions | forget, governance | n/a | multi-session dialogue | no system passes >1.5% of forget requests end to end | no |
| 2303.11366 | Reflexion | verbal self-reflection text in an episodic buffer | store | training-free | coding, decision-making | 91% pass@1 HumanEval (vs GPT-4 80%) | no |
| 2410.10813 | LongMemEval | benchmark, 500 questions, 5 abilities; index–retrieve–read framework | benchmark | n/a | chat assistants (contrast) | 30% accuracy drop across sustained interactions | no |
| 2506.07398 | G-Memory | 3-tier graph (insight, query, interaction) for multi-agent systems | store, retrieve, consolidate | training-free | MAS: embodied, QA | up to +20.89% success, +10.12% accuracy | no |
| 2509.25140 | ReasoningBank | distilled reasoning strategies from self-judged successes and failures; MaTTS | consolidate | training-free | web browsing, SWE | qualitative | no |
| 2602.02474 | MemSkill | memory operations as learnable, evolvable skills (controller, executor, designer) | store, update, evict | learned controller | LoCoMo, LongMemEval, ALFWorld | qualitative | no |
| 2606.20954 | LRE | KB-scale CPU-only learned scorer of task-critical history units | evict | learned (annotation-free possible) | long-running agents | 93% of full-history accuracy (41.1 vs 44.0); worst-case peak prompt −52% | no |
| 2609.33013 | Epistemics of agent memory | learned episodic boundaries and promotion level; ConsolidationBench; governed consolidation | consolidate, governance | learned | long-horizon agents | +22.7% task success at 7x compression; quality score does not predict transfer (ρ = −0.24) | no |
| 2304.03442 | Generative Agents | memory stream, reflection, retrieval for planning | store, retrieve, consolidate | prompting | 25-agent sandbox | qualitative | no |
| 2501.13956 | Zep / Graphiti | temporal knowledge graph | store, update, cross-session | n/a | enterprise agents | DMR 94.8% vs 93.4% (MemGPT); LongMemEval up to +18.5%, latency −90% | no |
| 2507.02259 | MemAgent (long-context) | segment reading with overwrite memory; RL (DAPO ext.) | update | RL | long-doc QA (borderline agent) | 8K ctx trained on 32K extrapolates to 3.5M with <5% loss | no |
| 2509.25911 | Mem-α | RL to construct core/episodic/semantic memory via tools | store, update | RL | chunked streams | trained ≤30k tokens, generalizes >400k | no |
| 2602.13967 | Neuromem (ICML 2026 per OpenAlex) | streaming insert/retrieve lifecycle testbed, 5 dimensions | benchmark | n/a | serving-stack memory | qualitative: degrades as memory grows | "shared serving stack" (weak) |
| 2606.24775 | Agent-native memory study | 4-module decomposition; 12 systems, 11 datasets | benchmark, governance | n/a | data-management view | no single architecture dominates | no |
| 2610.07309 | Retrieval admissibility | admissible/inadmissible labelling per memory–query pair | retrieve, governance | n/a | multi-principal memory | inadmissible disclosure measurable | no |
| 2305.10250 | MemoryBank | memory store with Ebbinghaus-curve forgetting/reinforcement by elapsed time and significance | store, update, forget | heuristic | companion chatbot (contrast) | qualitative | no |
| 2502.06975 | Episodic memory position | five properties of episodic memory; roadmap | position | n/a | long-term agents | none | no |
| 2507.03724 | MemOS | see detail above: plaintext / activation (KV) / parameter memory in MemCubes | all + lifecycle | n/a | LLM systems | abstract gives no numbers; §6.5 KV-injection TTFT study | yes in body (activation memory = KV) |
| 2510.18866 | LightMem | Atkinson–Shiffrin 3 stages: sensory filter, topic STM, LTM with offline sleep-time update | store, consolidate | n/a | LongMemEval, LoCoMo | accuracy up to +7.7%/+29.3%; tokens up to 38x/20.9x fewer | no ("decouples consolidation from online inference") |
| 2602.14038 | FluxMem | learned selector over multiple memory structures; BMM gate | store, consolidate | supervised | PersonaMem, LoCoMo | +9.18% / +6.14% avg | no |
| 2606.29178 | TraceRetain (ICML 2026 per web) | bounded store; interpretable utility features; evict lowest | evict, governance | heuristic | ALFWorld frozen agents | under 75% distractor writes P@5 holds 16.9→16.6% vs FIFO 15.8→3.8% | no |
| 2610.10590 | Agent-controlled forgetting | agent replaces tool results with notes in place, exact originals archived, recoverable | evict, governance | training-free | tool-using agents (OTel debugging) | 50% fewer cumulative input tokens; 17% more requests; no saving on a second pair | no |
| 2309.02427 | CoALA | conceptual framework: modular memory, internal/external action space, decision loop | framework | n/a | language agents | none | no |
| 2504.19413 | Mem0 | see detail above | store, consolidate, retrieve | n/a | multi-session chat | LOCOMO: +26% J vs OpenAI; p95 −91%; tokens −90% | no |
| 2507.22925 | H-MEM (EACL 2026 per OpenAlex) | multi-level semantic abstraction; positional index pointers to sub-memories; layer-by-layer routing | store, update, retrieve | n/a | LoCoMo | beats 5 baselines; no numbers | no |
| 2601.06377 | HiMem | Episode Memory (event-surprise segmentation) + Note Memory; conflict-aware reconsolidation | store, update, consolidate | n/a | long-horizon dialogue | no numbers | no |
| 2604.02280 | Budgeted forgetting | relevance-guided scoring + bounded optimization (recency, frequency, semantic alignment) | forget, governance | heuristic | conversational agents | motivation: LOCOMO degradation 0.455→0.05 across stages | no |
| 2608.02515 | LiveMem (seed) | fixed-capacity intrinsic memory state + bounded KV window; context turnover; state-aware serving | store, update, lifecycle | post-training | long-running assistants | best on LongMemEval among intrinsic memory methods (no numbers) | yes ("bounded KV window", "state-aware serving") |
| 2402.17753 | LoCoMo | benchmark of very long-term dialogues (≈300 turns, 9K tokens, up to 35 sessions) | benchmark | n/a | multi-session dialogue (contrast) | long-context LLMs/RAG lag humans | no |
| 2505.22101 | MemOS (short, MAG) | parametric / activation / plaintext as first-class resources; MemCube | lifecycle | n/a | LLM systems | none | "activation memory" only |
| 2508.06433 | Memp (Findings ACL 2026 per OpenAlex) | trajectories → step instructions and scripts; build/retrieve/update; deprecate | store, update, forget | n/a | TravelPlanner, ALFWorld | qualitative; transfers to weaker model | no |
| 2601.09913 | Continuum Memory Architecture | requirements: persistent storage, selective retention, associative routing, temporal chaining, consolidation | spec | n/a | long-horizon agents | qualitative vs RAG | no |
| 2605.12493 | LongMemEval-V2 | 451 questions, web-agent experience; AgentRunbook-R / -C | benchmark | n/a | web agents | AgentRunbook-C 72.5% vs RAG 48.5% | no |
| 2609.23466 | RPMem (seed) | session → model-independent latent memory → recurrent gate → backbone-specific LoRA | consolidate, cross-session | trained gate | PERMA | 85.52% (Qwen3-8B), +5.32 / +12.98 pts | no |
| 2409.07429 | Agent Workflow Memory | induce reusable workflows offline/online, provide selectively | store, distill | training-free | Mind2Web, WebArena | +24.6% / +51.1% relative success | no |
| 2506.06326 | MemoryOS | short/mid/long-term personal tiers; FIFO short→mid, segmented pages mid→long | store, update | heuristic | LoCoMo chat | +49.11% F1, +46.18% BLEU-1 (GPT-4o-mini) | no |
| 2508.19828 | Memory-R1 | Memory Manager learns ADD/UPDATE/DELETE/NOOP; Answer Agent filters; PPO/GRPO | store, update, delete | RL | LoCoMo, MSC, LongMemEval | beats baselines with 152 training QA pairs | no |
| 2601.18642 | FadeMem | adaptive exponential decay, dual-layer hierarchy; LLM conflict resolution and fusion | forget, consolidate | heuristic | MSC, LoCoMo, LTI-Bench | 45% storage reduction | no |
| 2606.19172 | User as Engram (seed) | per-user facts as hash-slot edits in an Engram table; shared reasoning adapter | parametric store | edit | personalization | ~33,000x smaller than per-user LoRA; 5.6x indirect reasoning | no |
| 2609.32521 | MemAgent (providers) | routing across heterogeneous memory providers; short-term gating; selective multi-provider storage | store, retrieve | supervised routing | GAIA, WebWalkerQA, xBench-DS | +10.0% avg accuracy; <0.3% overhead | no |
| 2308.10144 | ExpeL | gather experiences on training tasks, extract NL insights, recall at inference | store, distill | training-free | decision-making | qualitative | no |
| 2504.07952 | Dynamic Cheatsheet | self-curated evolving memory of strategies/code at test time | store, update | training-free | math, GPQA (borderline agent) | Game of 24: 10%→99% (GPT-4o) | no |
| 2507.07957 | MIRIX | six memory types (core, episodic, semantic, procedural, resource, knowledge vault) coordinated by multiple agents | store, retrieve, update | n/a | personal assistant, LOCOMO | +35% vs RAG on ScreenshotVQA with 99.9% less storage; LOCOMO 85.4% | no |
| 2601.01885 | AgeMem (ACL 2026) | see detail above | all | RL | 5 long-horizon benchmarks | qualitative in abstract | no |
| 2604.00131 | Oblivion | forgetting as decay of accessibility; uncertainty-gated read path; reinforcement write path | retrieve, forget | n/a | long-horizon agents | token cost −73% at 120K spans | no |
| 2607.27539 | Auditable deletion (seed) | support-vector gate over stored K/V rows per exchange in frozen Gemma 3; delete = exclude rows | forget, governance | training-free | assistant memory | 6/8 records pass recall+deletion; <2% perplexity cost; attack still detects prior storage | yes (in-model K/V rows) |
| 2610.26825 | MemT-1.0 (seed) | Gated DeltaNet-2 token-level memory + Mixture-of-Storage; 34B-token training | store, update | trained | agentic tasks ≤128K | 1.86x speedup, 66x less persistent storage vs full-context KV | yes (vs KV baseline) |

## Coverage receipt

planned shards m2-shard1..8, all returned by leaf (haiku). Planned units 53; covered 53; uncovered 0; coverage_complete = true.
