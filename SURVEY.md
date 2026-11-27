# Agent Context, Agent Memory and Agent-Specific KV-Cache Reuse (2023–2026): A Survey Toward a Jointly Governed Framework

*Literature cut-off: searches run on 2026-11-28. Every paper cited here was located on arXiv or at a venue and its abstract (at least) was fetched and read. Reading depth is given for every cited paper in §9.*

---

## 0. Scope, method and how to read this survey

### 0.1 What counts as an "Agent" workload here

The survey covers LLM agents that run **multi-turn autonomous loops**: chained tool calls, long-horizon reasoning, iterative task execution, cross-session continuation and dynamic memory updates. Ordinary chat, single-pass generation and retrieval-augmented generation (RAG) are **out of scope**. They appear only as *contrast*, marked `[contrast]`, when an agent method builds on them or departs from them (e.g., multi-turn chat KV retention, RAG non-prefix KV reuse). Surveys, position papers and conceptual frameworks are marked `[non-original]`. They are used only for framing, never as the sole support for a technical claim.

Two borderline groups are handled explicitly. (i) **Dialogue-evaluated memory systems.** Most agent-memory mechanisms (update, consolidation, forgetting, deletion) are developed and evaluated on multi-session conversational benchmarks such as LoCoMo and LongMemEval. They are included because they define the mechanisms an agent framework would reuse, but they are marked `agent (dialogue-evaluated)` in §9 so their transfer to tool-using agents is not assumed. Personalization memory (e.g., DPPM, User as Engram) is in the same group. (ii) **Exclusions.** General long-context KV compression or eviction with no agent workload (e.g., H2O, SnapKV) and general serving layers (e.g., LMCache, Mooncake) appear only as `[contrast]` baselines. Commercial products without a research paper (e.g., LangMem, Letta, Memobase) are mentioned only where a cited paper uses them as baselines, and are not cited as sources.

### 0.2 Search and verification protocol

| Item | Detail |
|---|---|
| Runs | Four ARIS `/research-lit` runs: Module 1 (context), Module 2 (memory), Module 3 (KV cache), cross-cutting coupling. |
| Sources that answered | arXiv API (≈100 queries in total), OpenAlex (14 queries), web search (8 queries), local PDFs. **Semantic Scholar returned HTTP 429 on every attempt, so it contributed nothing**. Venue-only papers that are not on arXiv and that OpenAlex did not surface may be missing. |
| Candidate sets | 45 (context) + 53 (memory, incl. 7 seeded from sibling tracks) + 50 (KV cache) + 24 (cross-cutting) + 4 recovered venue papers + 17 papers suggested by the Round-1 reviewer and verified on arXiv (≈190 in total). Every cited arXiv paper passed `verify_papers.py` (arXiv identity check; the 18 papers added after the module runs were verified in a final pass), and titles were re-checked at wiki ingest. The two DOI-only papers were confirmed through their OpenAlex records. |
| Extraction | Abstract-level extraction by read-only fan-out workers for the four module candidate sets (100% coverage); papers added later (recovered venue papers, reviewer leads) were read at abstract level by the author. Full text (PDF) read in part, by the author or by the wiki-enrichment workers, for the 24 papers marked **F** in §9. |
| Numbers | Every number in this survey is taken from the cited paper's abstract or PDF text. "Up to", averages and baselines are kept as the paper states them. Where a paper's abstract and body disagree, both are reported. |
| Venues | Stated only when an arXiv comment or journal-ref, a proceedings DOI, the venue's own page or proceedings PDF URL (including such URLs reported by OpenAlex), or the paper's camera-ready PDF gives it. Otherwise "arXiv preprint". |
| Knowledge base | `research-wiki/` (183 paper pages: one for each of the 182 cited papers (180 arXiv + 2 DOI-only) and one for the out-of-scope namesake arXiv:2607.25915 used only for disambiguation; 26 core pages have filled analysis sections, 22 of them from full text and 4 from the abstract only (Octopus and HeMeR, whose PDFs the author read for specific checks, hence F in §9; Bemula and SMem, which stay A); gaps G1–G12 are mirrored in `research-wiki/gap_map.md`). Notes per module: `notes/m1_context.md`, `notes/m2_memory.md`, `notes/m3_kv.md`, `notes/x_cross.md`. |

**Scope of absence claims.** When this survey says "no located work does X", it means none of the ≈190 verified candidates (and nothing else the searches returned) does X as of 2026-11-28. Closed production systems are not covered.

### 0.3 Named systems required by the brief

All four named systems exist as 2026 arXiv papers about agent KV caches. Each was verified by fetching the arXiv record and reading the PDF.

| Name | Verified paper | What it is |
|---|---|---|
| **Penelope** | "Rethinking KV Cache Eviction for Agentic LLM Serving", Fan et al., arXiv:2611.00391 | Head-of-history eviction after the shared prefix, keeping the cached suffix, over a unified GPU–CPU cache in SGLang (§3.3.1). Not to be confused with arXiv:2607.25915 ("Penelope: Localized Latent Recurrence…"), an unrelated latent-reasoning paper. |
| **KVTether** | "Capture the lifecycle: KV Cache management in ReAct Agents with KVTether", Fu et al., arXiv:2609.39819 | Lifecycle-aware KV management that traces harness semantics (§3.3.2). |
| **AgentKVShift** | "AgentKVShift: Efficient KV Cache Reuse for Agentic Memory Systems", Pandey et al., arXiv:2607.21604 | Non-prefix KV reuse for retrieved agent-memory units with probe-guided residual correction (§3.3.3). The arXiv record lists a publication date (2026-05-15) earlier than its 2607 identifier implies; noted, not resolved. |
| **Cache Engineering** | "Cache Engineering for Agents", Fu, Wang et al., arXiv:2610.28577 | Agent-issued KV operations (drop, repos) served by the AKV engine (§3.3.4). |

### 0.4 Traceability to the brief

Each enumerated item of the brief maps to the sections that cover it. "Thin" marks items with little agent-specific evidence; the survey says so instead of stretching a paper to fit.

| Brief item | Where | Evidence level |
|---|---|---|
| M1: construction, pruning, concatenation, dynamic update, window extension | §1.2 | strong |
| M1: prefix reuse / suffix preservation / dynamic summarization / redundancy cleaning / semantic filtering | §1.2 (rows C1–C9), §3.3.1 | strong, except semantic filtering (moderate) |
| M1 pain points: long-sequence cost; invalid recomputation; tool-return contamination; multi-turn fragmentation; window-limit interruption | §1.5 | strong / strong / **thin** / moderate / strong |
| M2 memory types: transient context, short-term working, long-term structured, episodic, skill | §2.2(a) | strong for all five |
| M2 innovations: lifecycle governance; semantic filtering; task-bound reuse; cross-session transfer; dynamic eviction | §2.2(c) | strong / moderate / strong / moderate / strong |
| M2 disconnect from inference engine and KV cache | §2.5, §4 | strong |
| M3 techniques: prefix reuse; semantic cache reuse; lifecycle-aware; trajectory-specific; quantized; distributed | §3.2 | strong / **thin** (plan- and response-level only) / strong / strong / moderate / moderate |
| M3 operations: reuse, update, eviction, compression, persistence, cross-turn reuse, cross-task migration | §3.2 (K1–K8), §3.3, G9 | strong / moderate (KEEP, HeMeR, AKV) / strong / moderate / moderate (persistent Q4 KV 2603.04428; GPU–CPU–SSD tiers in K8) / strong (K2) / **thin**: no located agent work migrates KV across tasks; the closest are cross-agent and cross-model reuse (K5) and plan-level reuse (K6) |
| M3 named systems | §0.3, §3.3 | all four verified |
| M3 shortcomings: memory hierarchy ignored; multi-turn redundancy/invalidation; tool-call misalignment; low long-horizon reuse; context-iteration recomputation; cache–memory decoupling | §3.5 | strong for all six |
| Cross-cutting coupling and the integration claim | §4 | strong, scoped (§4.4) |
| Pain points, gap table, innovation entry points | §5, §6, §7 | — |

---

## 1. Module 1 — Agent context management

### 1.1 Development trajectory

**2023: the context window as scarce memory.** MemGPT (arXiv:2310.08560) framed the prompt as an operating system's main memory. The main context holds system instructions, a working context and a FIFO message queue. Recall storage and archival storage sit outside it, and the model moves data across the boundary with self-issued function calls. A queue manager raises a "memory pressure" warning before eviction (the paper's example threshold is 70% of the window) and flushes the queue at the limit. Agent harnesses of the period, such as the agent-computer interface of SWE-agent (arXiv:2405.15793), mostly appended history and hid old observations behind placeholders. That default is described in the Complexity Trap study (arXiv:2508.21433).

**2025: compression becomes the default, then gets measured.** Three lines emerged. (i) *LLM summarization*: ReSum (arXiv:2509.13313) periodically replaces web-agent history with a summary and trains with segment-level GRPO. ACON (arXiv:2510.00615) optimizes natural-language compression guidelines. SUPO (arXiv:2510.06727) trains summarization end to end with RL. (ii) *Learned constant-size state*: MEM1 (arXiv:2506.15841) trains an agent to rewrite one internal state each turn. (iii) *Cheap baselines*: the Complexity Trap study found that masking old observations is as effective as LLM summarization for SE agents.

**Late 2025: the agent manages its own context.** Context becomes an action. Context-Folding (arXiv:2510.11967) adds branch/return actions. AgentFold (arXiv:2510.24699) learns multi-scale folding. CAT (arXiv:2512.22087) exposes context maintenance as a callable tool over a structured workspace. ACE (arXiv:2510.04618) treats context as an evolving playbook.

**2026: lifecycle, recoverability and cache awareness.** Context items become objects with lifecycles. Beyond Compaction / CWL (arXiv:2606.11213) uses typed, dependency-linked episodes with deterministic eviction. Self-GC (arXiv:2607.00692) uses indexed context objects with recoverable sidecars and cache-aware commits. Scroll (arXiv:2608.21690) keeps an append-only event log with a recoverable eviction index. Folio (arXiv:2611.16627) and ReFold (arXiv:2610.07863) add multi-resolution, reversible folding. At the same time, cost studies show that the interaction with prompt/KV caching dominates real cost: Don't Break the Cache (arXiv:2601.06007), Beyond Token Savings (arXiv:2609.32961) and CACHELINT (arXiv:2610.34817). This leads to cache-aligned designs: ReFold, TokenPilot (arXiv:2606.17016), SmoothAgent (arXiv:2607.00151), and model-driven compaction with KV reuse (arXiv:2611.34147).

### 1.2 Classification of mainstream methods

The brief's five governance operations map onto the rows as follows. *Prefix reuse*: C9. *Suffix preservation*: C1, C5 and Penelope in §3.3.1. *Dynamic summarization*: C2, C3. *Redundancy cleaning*: C1, C6, C7. *Semantic filtering*: C6, C8.

| # | Class | Mechanism | Representative work (arXiv / DOI) | Depth |
|---|---|---|---|---|
| C1 | Masking / truncation / sliding window | Drop or placeholder old observations; keep a recent window | Complexity Trap 2508.21433; DeepMiner dynamic window 2510.08276; masking regime map 2606.00408 | F / A / A |
| C2 | LLM summarization / compaction | Periodically rewrite history into a summary | ReSum 2509.13313; ACON 2510.00615; SUPO 2510.06727; PAACE 2512.16970; CoMem (asynchronous) 2605.30842 | A / F / A / A / A |
| C3 | Learned compression or constant state | RL/SFT teaches *what* to keep | MEM1 2506.15841; ContextBudget/BACM-RL 2604.01664; AdaCoM 2605.30785 | A |
| C4 | Folding / branching | Sub-trajectories collapse to a return summary | Context-Folding 2510.11967; AgentFold 2510.24699; FoldAct 2512.22733; AgentSwing 2603.27490; U-Fold 2601.18285 | F / A / A / A / A |
| C5 | Agent-controlled context tools | Context maintenance as an explicit tool, API or file the model edits | CAT 2512.22087; ACM 2607.23809; Focus 2601.07190; ARC 2601.12030; model-driven compaction 2611.34147; StateLM 2602.12108; Context Language Models (context as a file) 2609.37725 | A (2611.34147: F) |
| C6 | Object/lifecycle-based, recoverable eviction; redundancy removal | Typed items, dependency or supersession analysis, recoverable archives; removal of useless, redundant or expired content | CWL 2606.11213; Self-GC 2607.00692; Scroll 2608.21690; Folio 2611.16627; DTOC 2609.26121; agent-controlled forgetting 2610.10590; Contexture 2611.26980; AgentDiet 2509.23586 (FSE 2026); Recursive Language Models (prompt as environment) 2512.24601 | A (Contexture: F) |
| C7 | Tool-output pruning / externalization | Keep only the needed evidence of a tool result; pointers to the rest | Squeez 2604.04979; context-window-overflow pointers 2511.22729 | A |
| C8 | Latent / soft-token compression | Replace text history or tool observations with latent tokens | ASTC 2610.41291; Coca-Cola 2611.06500 | A |
| C9 | Cache-aligned context management | Keep the cacheable prefix stable; batch or pre-compute edits | Don't Break the Cache 2601.06007; ReFold 2610.07863; TokenPilot 2606.17016; SmoothAgent 2607.00151; CACHELINT 2610.34817 | F / A / A / A / A |
| C10 | Evolving playbooks / orientation maps | Persistent curated context across runs | ACE 2510.04618; PEEK 2605.19932; ContextEvo 2609.34649 | A |

*Reading the table.* Each paper is listed once, under its primary mechanism. Two other axes cut across the rows: who decides (harness rule, external model, or the agent itself; C5 is the agent-controlled subset) and whether the cache is considered (C9). Rows C2 and C3 differ in the operator, not the training: C2 rewrites history into an explicit summary, even when the summarizer is RL-trained (ReSum, SUPO), whereas C3 learns a state with no separate summary step. C9 and C6 are *harness-side* policies; their engine-side counterparts are K3–K4 in §3.2. Context Language Models (C5) also co-design an engine-side Suffix Cache Reuse, listed under K4.

### 1.3 Representative work in detail (full text read)

**MemGPT (arXiv:2310.08560).** *Principle*: OS-style virtual context. The bounded main context holds system instructions, a working context and a FIFO queue. Unbounded recall storage and archival storage sit outside, and the LLM pages data in and out with function calls. *Adaptation to agents*: the queue manager warns of memory pressure before evicting, so the model can save what matters first. Function chaining supports multi-step retrieval. *Limits*: all movement is in text; every page-in or page-out changes the prompt, and the design has no notion of the inference engine's cache.

**The Complexity Trap (arXiv:2508.21433; NeurIPS 2025).** *Finding*: in SWE-agent on SWE-bench Verified, across five model configurations, observation masking halves cost relative to the raw agent while matching, and sometimes slightly exceeding, the solve rate of LLM summarization. A hybrid lowers cost by a further 7% vs masking and 11% vs summarization. *Mechanism-level insight*: summarization causes "trajectory elongation" (longer runs), and summary calls cost up to 7.2% of instance cost. Each summarization call processes a unique sequence of turns, so cache reuse is limited to the summarizer's system prompt, even though on some APIs cache hits are up to 10x cheaper than misses. This is the earliest located evidence that **context policy and cache economics are entangled**.

**ACON (arXiv:2510.00615).** *Principle*: optimize the compressor's natural-language guidelines rather than model weights. Failure analysis contrasts trajectories that succeed without compression with ones that fail with it, and an LLM rewrites the guidelines. The optimized compressor is then distilled into smaller models. It compresses both history and the latest observation. *Results*: peak tokens down 26–54% on AppWorld, OfficeBench and multi-objective QA with better task success than compression baselines, and up to 46% improvement for smaller LMs. *Limit*: every compression rewrites the prompt, so the cached prefix is lost after the compression point.

**Context-Folding / FoldGRPO (arXiv:2510.11967).** *Principle*: two actions, branch (open a sub-trajectory) and return (summarize and rejoin), after which the branch's steps are removed. *Cache adaptation*: on return the agent **rolls the KV cache back to the branch position**, whose prefix is unchanged, so folding costs no re-prefill. This is one of the few context methods designed around KV state. *Training*: FoldGRPO adds token-level process rewards, an Unfolded Token Penalty and an Out-of-Scope Penalty. *Results*: with a 32K active budget and at most 10 branches, pass@1 is 62.0% on BrowseComp-Plus and 58.0% on SWE-Bench Verified, beating baselines that use a 327K window. RL adds 20.0 and 8.8 points.

**Don't Break the Cache (arXiv:2601.06007).** *Finding*: across OpenAI, Anthropic and Google, over 500+ DeepResearch Bench agent sessions with 10,000-token system prompts, provider prompt caching cuts API cost by 41–80%. The abstract reports a 13–31% improvement in time to first token. The paper's own Table 2 is more varied: 6.1% (Gemini 2.5 Pro, system prompt only) to 22.9% (Claude Sonnet 4.5), and two regressions, −8.8% for GPT-4o with full-context caching and −2.9% for Gemini 2.5 Pro when excluding tool results. Naive full-context caching can *increase* latency, because dynamic tool calls and results trigger cache writes that are never reused. Caching only the system prompt, or excluding dynamic tool results via explicit cache breakers, is more consistent. The paper also notes that changing tool definitions, for example through MCP tool discovery, invalidates the cached prefix.

**Model-driven compaction (arXiv:2611.34147).** Giving the model a context API in an open-source agent harness lets it decide when and what to compact. GPT 6.1 goes from 21% to 56% at a 32K budget on OfficeQA Pro v2, and Kimi uses up to 41% fewer input tokens. Engines can reuse the KV of the unchanged suffix after an edit, cutting prefill by up to 15% per request.

### 1.4 Technical advantages and disadvantages

| Class | Advantages | Disadvantages (with evidence) |
|---|---|---|
| C1 masking/window | No model calls; keeps the prefix cacheable up to the masked span; strong baseline (2508.21433) | Benefit is regime-dependent, an asymmetric inverted-U against model capability (2606.00408); in ALFWorld, naive eviction cuts run success from 56.7% (full history) to 22.0%, and preserving or re-surfacing only the plan does not recover the gap (2606.22953) |
| C2 summarization | Unbounded horizon; human-readable state | Extra model calls and trajectory elongation (2508.21433); irreversible loss; each compaction rewrites the prefix and discards KV (2610.28577, 2610.07863) |
| C3 learned compression | Learns task-specific retention; constant memory (MEM1: 3.5x performance at 3.7x less memory vs a 14B baseline) | Needs training per model/task; policy tied to one agent (AdaCoM reports a fidelity–reliability trade-off across agents, 2605.30785) |
| C4 folding | Large active-context cuts (10x in 2510.11967); natural fit to sub-tasks | Needs RL; FoldAct reports gradient dilution and self-conditioning collapse when summaries are treated as ordinary actions (2512.22733) |
| C5 agent-controlled | Adapts timing to the task (ARC: up to +11% on BrowseComp-ZH) | Models differ widely in when and how aggressively they compact (2611.34147); the extra tool calls add turns |
| C6 lifecycle/recoverable | Recoverability (DTOC, Scroll, Folio); dependency-aware (CWL: 89 sequential tasks over 80M tokens with no measured accuracy loss) | Mostly text-level; except for Self-GC's cache-aware commit and Contexture, they do not coordinate with the engine's KV |
| C7 tool-output pruning | Targets the largest token source (Squeez 2604.04979 removes 92% of input tokens at 0.86 recall) | Evidence substitution: reading tool output through an index cost GPT-5.1/5.2 11.3/7.9 accuracy points (2610.26836) |
| C8 latent compression | High ratios (Coca-Cola 2611.06500: 70.01–89.24% fewer tokens) | Model-specific; not inspectable; ASTC (2610.41291) depends on hybrid Gated-DeltaNet models |
| C9 cache-aligned | Directly attacks re-prefill (SmoothAgent 2607.00151: TTFT up to 11.9x lower; ReFold 2610.07863: KV memory per session halved) | Each covers one edit type; no shared contract with memory (§4) |

### 1.5 Core bottlenecks (the brief's five pain points)

1. **High inference cost for long sequences.** Token count is a poor proxy for cost. Across ≈35,000 runs on SWE-bench Verified and Terminal-Bench, policies using about a third as many tokens took 20–80% longer than the uncompressed agent (Beyond Token Savings, arXiv:2609.32961). Prompt caching changes cost by 41–80% (2601.06007). Cost therefore depends on cache reuse, not tokens alone.
2. **Invalid recomputation caused by context iteration.** Any edit to the prefix discards the KV after the edit point. Trim-based context engineering cost 1.85x the full-context baseline in Cache Engineering's measurement, and summary-based engineering cut cost by only about 7% while losing 5 accuracy points (arXiv:2610.28577, GPT-OSS-120B on 100 BrowseComp-Plus tasks). Summarizer calls themselves get little cache reuse (2508.21433). Context transformations invalidate KV and force re-prefill (SmoothAgent 2607.00151; TokenPilot 2606.17016).
3. **Context contamination from tool-returned information — thin evidence.** Located agent-specific evidence on *volume*: superseded tool outputs make up 64% of recorded final-history tokens in Contexture's traces (2611.26980); AgentDiet finds useless, redundant and expired information throughout coding-agent trajectories and removes it with 39.9–59.7% fewer input tokens at unchanged performance (2509.23586); only a small fraction of a tool observation matters for the next step (Squeez, 2604.04979). On *misleading* content: retrieving tool output instead of keeping it in context causes "evidence substitution" (2610.26836), and an inserted irrelevant block makes a 400-step ledger task fail its counter in 20 of 20 seeds (2610.20633). Adversarial content has been measured for *memory* rather than tool returns: in MemoryDojo, malicious instructions stored in one session propagate through memory to later sessions, and all five tested memory systems are susceptible (2611.09721); TrustMem reports that memory updates can omit, corrupt or hallucinate content (2606.25161). No located paper measures semantic contamination from tool returns within a run separately from volume. Security work on artifacts embedded in the user request (arXiv:2601.10758) concerns the request, not tool returns, so it is not used as evidence here.
4. **Fragmentation across multi-turn interactions.** In chat `[contrast]`, multi-turn performance drops 39% on average versus single-turn, and models that take a wrong turn do not recover (arXiv:2505.06120; ICLR 2026). In agents, Plans Fade Fast (2606.22953) reports two separate findings: replay pairing shows that the hidden-state contrast from retaining a plan exchange decays quickly after the first post-plan action (4.1x on Llama-3.1-70B), yet history still matters, since naive eviction lowers ALFWorld success from 56.7% to 22.0% and keeping only the plan does not recover it; the authors conclude that context policies must preserve broader task state, not plans alone. Summarization loses details irreversibly (AgentFold 2510.24699; U-Fold 2601.18285 names irreversible loss of constraints and intermediate facts as a failure mode of folding; ACM 2607.23809 notes that compression incurs information loss and is triggered by rigid heuristic rules).
5. **Long-task interruption caused by window limits.** LOCA-bench (2602.07962) shows performance degrades as environment state grows ("context rot"). Methods extend the horizon: about 100 turns in 32K with a dynamic window (2510.08276), 4,897 interaction steps with Predictive Adaptive Context Extraction (PACE, ACL 2026, DOI 10.18653/v1/2026.acl-long.1252; distinct from the KV engine PACE 2611.10240 in §3), and 89 tasks over 80M tokens with CWL (2606.11213). But each extension is text-level, and as tokens accumulate the KV cache, not the text, becomes the binding resource (§3).

---

## 2. Module 2 — Agent memory management paradigms

### 2.1 Development trajectory

**2023: memory as text the agent writes for itself.** Generative Agents (arXiv:2304.03442) keep a natural-language memory stream, synthesize it into reflections and retrieve from it to plan. Reflexion (arXiv:2303.11366) stores verbal self-reflections in an episodic buffer that conditions later trials (91% pass@1 on HumanEval). Voyager (arXiv:2305.16291) grows a library of executable skills. ExpeL (arXiv:2308.10144) distils insights from experience. MemoryBank (arXiv:2305.10250) adds Ebbinghaus-curve forgetting. MemGPT (arXiv:2310.08560) gives memory an OS-like hierarchy. CoALA (arXiv:2309.02427, `[non-original]`) supplies the vocabulary of working, episodic, semantic and procedural memory.

**2024: workflows and benchmarks.** Agent Workflow Memory (arXiv:2409.07429) induces reusable workflows, with 24.6% and 51.1% relative success gains on Mind2Web and WebArena. LoCoMo (arXiv:2402.17753) and LongMemEval (arXiv:2410.10813) make long-term memory measurable. Both are conversational, so `[contrast]` for agent tasks.

**2025: memory systems and learned memory operations.** Structured stores appear: A-MEM's linked notes with memory evolution (arXiv:2502.12110), Zep's temporal knowledge graph (arXiv:2501.13956), Mem0's ADD/UPDATE/DELETE/NOOP pipeline (arXiv:2504.19413), and G-Memory's three-tier graph for multi-agent systems (arXiv:2506.07398). Multi-type designs follow: MIRIX's six memory types (arXiv:2507.07957), MemoryOS's short/mid/long tiers (arXiv:2506.06326) and MemOS (arXiv:2507.03724; its short vision paper arXiv:2505.22101 is `[non-original]`), which adds KV-cache "activation memory". Memory operations become learnable: Memory-R1 (arXiv:2508.19828) with RL over ADD/UPDATE/DELETE/NOOP, Mem-α (arXiv:2509.25911) and MemAgent (arXiv:2507.02259; long-document QA, `[contrast]`). Experience and skill memory grow through ReasoningBank (arXiv:2509.25140) and Memp (arXiv:2508.06433). LightMem (arXiv:2510.18866) moves consolidation offline.

**2026: unified control, lifecycle, forgetting and memory-native models.** AgeMem (arXiv:2601.01885; ACL 2026) puts long-term and short-term memory into one RL-trained policy; MemRL (2601.03192) applies runtime RL to episodic memory without weight updates. Forgetting and eviction become research objects: FadeMem 2601.18642, Oblivion 2604.00131, budgeted forgetting 2604.02280, TraceRetain 2606.29178, LRE 2606.20954. So do lifecycle, trust and governance: AMV-L 2603.04443, consolidation epistemics 2609.33013, TrustMem 2606.25161, ChronoMem versioning 2607.27773, retrieval admissibility 2610.07309, the Bemula forgetting benchmark 2610.18052, auditable deletion 2607.27539 and the MemoryDojo poisoning benchmark 2611.09721. Parametric and latent memory move into the model: RPMem 2609.23466, DPPM 2610.11776, User as Engram 2606.19172, Metis 2607.26760, MemT-1.0 2610.26825, LiveMem 2608.02515. KV-form memory appears for embodied agents (KEEP 2602.23592, DAC 2026; HeMeR 2611.16487). Systems studies treat memory as a data-management problem: "Are We Ready For An Agent-Native Memory System?" 2606.24775 and Neuromem 2602.13967.

### 2.2 Classification of mainstream methods

**(a) By memory type (the brief's hierarchy).**

| Type | Storage form | Retrieval | Update | Forgetting | Distillation | Representative (arXiv / DOI) |
|---|---|---|---|---|---|---|
| **Transient context memory** (what is in the prompt / KV now) | prompt tokens and their KV | positional (attention) | append, edit (Module 1) | masking, eviction, KV drop | summarization, folding | MemGPT main context 2310.08560; LiveMem bounded KV window 2608.02515; MemOS activation memory 2507.03724; Module 1 methods |
| **Short-term working memory** | compact state or summaries within a task | always in context | rewritten each turn or step | overwritten | merged into the state | MEM1 2506.15841; AgeMem STM tools (RETRIEVE/SUMMARY/FILTER) 2601.01885; CAT short-term interactions 2512.22087; MemoryOS short-term tier 2506.06326; MIRIX core memory 2507.07957 |
| **Long-term structured memory** | vector store, knowledge graph, linked notes, tiers; or parameters/latent state | embedding, graph traversal, index routing | LLM-decided ADD/UPDATE/DELETE; link evolution; temporal invalidation | decay, utility scores, explicit deletion | consolidation into higher-level notes or weights | Mem0/Mem0g 2504.19413; Zep 2501.13956; A-MEM 2502.12110; H-MEM 2507.22925; MemOS 2507.03724; RPMem 2609.23466; MemT-1.0 2610.26825 |
| **Episodic memory** | time-stamped events, reflections, trajectories | recency + relevance + importance | append and reflect | decay; reconsolidation | reflection → semantic insight | Generative Agents 2304.03442; Reflexion 2303.11366; ExpeL 2308.10144; HiMem 2601.06377; position paper 2502.06975 `[non-original]` |
| **Skill / procedural memory** | code, workflows, step instructions, plan templates | task matching | refine or contrast successes and failures | deprecate | trajectories → procedures | Voyager 2305.16291; AWM 2409.07429; Memp 2508.06433; hierarchical procedural memory 2512.18950 (2,851 trajectories → 187 procedures); LEGOMem 2510.04851; Agentic Plan Caching 2506.14852 |

**(b) By representation.** Textual or graph stores outside the model; experience and skill libraries; **parametric** memory (RPMem maps a backbone-agnostic latent memory to LoRA; DPPM 2610.11776 fuses an evidence path and a delta path into history-conditioned LoRA adapters; User as Engram writes per-user facts into hash slots of an Engram table); **latent/intrinsic** memory (Metis's memory attention; MemT-1.0's Gated DeltaNet-2 token-level updates; LiveMem's fixed-capacity state); and **KV-as-memory** (MemOS activation memory; persistent per-agent Q4 KV, arXiv:2603.04428; KV blocks gated by biometric identity, BIO-MEMART 2609.08566).

**(c) By management innovation (the brief's five agent-specific innovations).**

| Innovation | What has been done (arXiv / DOI) | Evidence level |
|---|---|---|
| **Memory lifecycle governance** | MemOS lifecycle states, versioning and audit (2507.03724); AMV-L utility-scored lifecycle tiers, 3.1x throughput and 4.4x lower p99 latency vs TTL retention (2603.04443); governed consolidation with poison resistance, reversibility and audit (2609.33013); ChronoMem version control and semantic rollback (2607.27773); retrieval admissibility across principals and lifecycle states (2610.07309) | strong (system and governance designs); weak on measured end-to-end guarantees |
| **Semantic memory filtering** | AgeMem FILTER (2601.01885); Oblivion uncertainty-gated reads, up to 73% lower token cost at 120K-token spans (2604.00131); LightMem sensory filtering (2510.18866); MemAgent routing across heterogeneous providers, +10.0% average accuracy (2609.32521); FluxMem structure selection (2602.14038) | moderate |
| **Task-bound memory reuse** | AWM (2409.07429); Memp (2508.06433); ReasoningBank (2509.25140); LEGOMem (2510.04851); Dynamic Cheatsheet (2504.07952; math and knowledge tasks, `[contrast]`); Agentic Plan Caching, 50.31% lower cost and 27.28% lower latency on average (2506.14852) | strong |
| **Cross-session memory transfer** | RPMem compiles sessions into model-independent latent memory and maps it to backbone-specific LoRA, 85.52% on PERMA, transferable across backbones (2609.23466); Memp transfers procedural memory to weaker models (2508.06433); Zep temporal KG (2501.13956); LongMemEval-V2 tests environment experience for web agents (2605.12493) | moderate |
| **Dynamic memory eviction** | TraceRetain bounded store with utility features, robust to 75% distractor writes (2606.29178); FadeMem decay plus fusion, 45% storage reduction (2601.18642); LRE kilobyte-scale learned scorer, 93% of full-history accuracy (2606.20954); budgeted forgetting (2604.02280); MemoryBank Ebbinghaus forgetting (2305.10250) | strong |

### 2.3 Representative work in detail (full text read)

**MemOS (arXiv:2507.03724).** *Principle*: memory as an OS-managed resource. Three types, plaintext, activation (KV cache plus hidden states) and parameter memory, are wrapped in **MemCubes** whose metadata carry provenance, versioning and governance attributes. *Scheduling*: MemScheduler picks the type per task. Stable, frequently accessed content becomes activation memory (KV) to cut prefill; reusable rules are distilled into parameters; session-specific facts stay in plaintext. Plaintext recalled across sessions can be promoted to KV, and under-used KV demoted and archived. MemLifecycle models states (Generated, Activated, Merged, Archived) with snapshot/rollback; MemGovernance handles access control and audit. *Evidence*: on LoCoMo with GPT-4o-mini, MemOS has the best overall LLM-judge score (75.80, vs Memobase 72.01 and Mem0 64.57), but Memobase (a product baseline in MemOS's evaluation) has the higher overall F1 (50.18 vs 45.27). In a KV-injection study that assumes memory is already pre-processed and cached on GPU, Qwen2.5-72B gets a 91.4% TTFT reduction in a long-context, short-query setting. *Gap*: this is the most complete memory↔KV design located, but the KV path is evaluated only in HuggingFace Transformers on one GPU. Cross-type migration, rollback and KV staleness after a memory update are described, not measured. There is no shared serving engine with prefix sharing or eviction pressure, and no harness context editing.

**AgeMem (arXiv:2601.01885; ACL 2026).** *Principle*: one policy controls both memories through six tools: ADD/UPDATE/DELETE on long-term memory and RETRIEVE/SUMMARY/FILTER on the context. It is trained with three-stage progressive RL and step-wise GRPO, with penalties for redundant storage, excessive tool use and context growth. *Evidence*: on ALFWorld, SciWorld, PDDL, BabyAI and HotpotQA, averages of 41.96% (Qwen2.5-7B) and 54.31% (Qwen3-4B) beat LangMem, A-Mem, Mem0 and Mem0g by 4.82 and 8.57 points over the best baseline. *Gap*: the context/memory unification is at the text level. Efficiency is measured only as prompt tokens (3.1–5.1% fewer than a RAG-based variant), with no KV or serving-engine measurement.

**Mem0 (arXiv:2504.19413).** *Principle*: an extraction phase emits candidate facts from the new message pair, an asynchronously refreshed summary and the last messages. An update phase compares each fact with the top similar memories and lets the LLM choose ADD, UPDATE, DELETE or NOOP. Mem0g stores a labeled graph and marks obsolete relations invalid instead of deleting them. *Evidence*: on LOCOMO, a 26% relative LLM-as-a-Judge gain over OpenAI's memory, 91% lower p95 latency and >90% token-cost saving versus full context. Full context still keeps the highest judge score (72.90). *Gap*: conversational evaluation only, and LLM calls on every message pair.

**A-MEM (arXiv:2502.12110).** *Principle*: Zettelkasten-style notes (content, keywords, tags, description, embedding, links). New notes link to neighbours, and **memory evolution** rewrites the neighbours' descriptions. *Evidence*: about 1,200 tokens per memory operation. In the ablation (GPT-4o-mini, multi-hop F1), removing both linking and evolution drops the score from 27.02 to 9.65. *Gap*: in-place rewriting of stored notes means any cached encoding of those notes goes stale. A-MEM is exactly the kind of "agentic memory" whose re-encoding cost AgentKVShift targets (§3.3.3).

**Agent-native memory systems study (arXiv:2606.24775).** Decomposes agent memory into representation/storage, extraction, retrieval/routing and maintenance, and evaluates 12 systems and two baselines on 11 datasets. No single architecture dominates; effectiveness depends on how well the memory structure matches the workload bottleneck, and localized maintenance is cheaper than global reorganization. The study treats memory as a data-management system and does not consider the inference layer.

### 2.4 Technical advantages and disadvantages (by memory paradigm)

| Paradigm | Applicable scenario | Advantages | Disadvantages / implementation limits |
|---|---|---|---|
| Flat textual/vector store (Mem0, MemoryBank) | personalization, multi-session assistants | simple; model-agnostic; cheap retrieval | LLM calls per write; retrieved text must be re-encoded every time (§2.5) |
| Structured graph / linked notes (Zep, A-MEM, G-Memory, H-MEM) | relational and temporal facts; multi-agent collaboration traces | multi-hop and temporal reasoning (Zep 2501.13956: 94.8% vs MemGPT 93.4% on DMR) | in-place updates rewrite stored text; graph maintenance cost (Mem0g search latency higher than Mem0, 2504.19413) |
| OS-style hierarchical tiers (MemGPT, MemoryOS, MIRIX, MemOS) | long-running assistants | explicit promotion/demotion between tiers | tier policies are heuristic; only MemOS includes the KV tier, and it is not evaluated in a serving engine |
| Experience / skill memory (AWM, Memp, ReasoningBank, Voyager) | repeated task families, web and embodied agents | large task-level gains; transferable | needs reliable success signals; quality scores do not predict transfer (ρ = −0.24, 2609.33013) |
| Learned memory operations (Memory-R1 2508.19828, Mem-α 2509.25911, AgeMem 2601.01885, MemSkill 2602.02474) | long-horizon agents with sparse rewards | learns what to store and forget (Memory-R1 trains on 152 QA pairs) | training cost; fixed tool sets; text-level only |
| Parametric memory (RPMem, User as Engram) | per-user or per-agent persistence | constant update cost; no context tokens (User as Engram: ~33,000x smaller footprint than per-user LoRA) | deletion is hard (auditable deletion still leaves detectable traces, 2607.27539); training required |
| Latent / memory-native models (Metis 2607.26760, MemT-1.0 2610.26825, LiveMem 2608.02515, MSA 2603.23516) | very long streams; continuity after context turnover | memory state survives context eviction; MemT-1.0: 1.86x end-to-end speedup and 66x less persistent storage than full-context KV at 128K | new architectures and serving paths; prefix caching for recurrent states is still an open serving problem (HiState 2610.41508) |
| KV-as-memory (MemOS activation memory, persistent Q4 KV 2603.04428, BIO-MEMART 2609.08566) | hot, stable memory; edge multi-agent | skips prefill (Q4 KV reload: TTFT up to 136x faster than re-prefill) | model-specific; position and context dependence of KV (§3.5, §4.3) |

### 2.5 Core bottlenecks, including the disconnect from the inference engine and KV cache

1. **Every retrieval is re-encoded.** Agent memory systems return text, which the engine must prefill again on every retrieval. For structured agentic memories this "dominates prefill latency", and RAG-oriented selective-recompute methods degrade on such units (AgentKVShift, arXiv:2607.21604). MemOS (2507.03724) shows the potential of KV-form memory (91.4% TTFT reduction in one setting) but outside a serving engine.
2. **Memory updates do not reach cached state.** Mem0's UPDATE/DELETE and A-MEM's memory evolution rewrite stored items in place. No located text-memory system tracks which cached KV encodes a now-stale item. Two embodied-agent systems are the exceptions. KEEP (arXiv:2602.23592; DAC 2026) stores memory as KV and notes that frequent KV updates undermine reuse; it groups memory at mixed granularity and recomputes cross-group attention selectively, with a 2.68x speedup over text-based memory on ALFRED and +4.13% success with 1.90x lower TTFT than CacheBlend. HeMeR (arXiv:2611.16487; NeurIPS 2026 Oral per its arXiv comment) reconciles only the KV ranges affected by memory insert, evict or reorder. Both target single embodied agents. KEEP is implemented on top of vLLM (about 2.8K lines; one A6000 per model). HeMeR's appendix lists PyTorch, HuggingFace Transformers and PEFT on 2× RTX A6000, and its limitation section leaves concurrent multi-agent updates to shared memory and KV consistency unaddressed.
3. **Forgetting is not honored end to end.** Across six mainstream memory systems and three backbones, no configuration passes more than 1.5% of forget requests end to end (Bemula, arXiv:2610.18052). Auditable deletion from addressable K/V rows passes recall and deletion checks on six of eight records at under 2% perplexity cost, yet a per-record attack can still tell edited memory from never-stored memory (arXiv:2607.27539). At the serving layer, KV retained across a logical rollback keeps influencing decisions (§4.3).
4. **Evaluation cannot see the cost or benefit.** A persistent reasoning-trace tier adds +0.368 MiB of peak KV with no detectable accuracy change (+0.015, 95% CI [−0.011, +0.046]). The authors argue the null is structural: single-question benchmarks give each item its own evidence (arXiv:2610.07782). Memory quality degrades as memory grows under streaming insertion (Neuromem, 2602.13967). No single memory architecture dominates (2606.24775).
5. **Write-path cost.** LLM calls on every write (Mem0 2504.19413; A-MEM 2502.12110, about 1,200 tokens per memory operation) are one reason LightMem moves consolidation offline ("sleep-time" updates, 2510.18866). None of these schedules memory maintenance against inference-engine load.
6. **Memory-native models need a new serving path.** Intrinsic memory states (LiveMem, MemT-1.0, Metis) avoid re-encoding but cannot use token-addressable prefix caches as they are. For hybrid models, prefix reuse needs recurrent-state checkpoints, and agents revisit prefixes whose checkpoints were never saved or were evicted, which forces dedicated checkpoint management (HiState, arXiv:2610.41508). Deleting from such states is unsolved.

---

## 3. Module 3 — KV-cache reuse in inference engines for Agent workloads

### 3.1 Development trajectory

**2023–2024: a general substrate, built for chat and RAG.** Prefix sharing via radix trees (SGLang/RadixAttention, arXiv:2312.07104), modular prompt caching (Prompt Cache, arXiv:2311.04934; MLSys 2024; `[contrast]`) and KV-centric disaggregation (Mooncake, arXiv:2407.00079; `[contrast]`) set the defaults; SGLang is the substrate most agent work builds on, not an agent method itself. Two lines are `[contrast]`. Multi-turn chat retention: Pensieve (arXiv:2312.05516) and CachedAttention (arXiv:2403.19708). RAG non-prefix reuse: CacheBlend 2405.16444, EPIC 2410.15332, Block-Attention 2409.15355, KVLink 2502.16002. The first agent-aware serving work targets **tool interception**: InferCept (arXiv:2402.01869) finds that discarding and recomputing context at each external interaction wastes 37–40% of forwarding time. Conveyor (arXiv:2406.00059) overlaps tool execution with decoding, and Parrot (arXiv:2405.19888) exposes application data flow to the server.

**2025: program-level and multi-agent awareness.** Autellix (arXiv:2502.13965) schedules calls with program-level context. Multi-agent workflows get cache managers driven by workflow structure: KVFlow 2507.07400, TokenCake 2510.18586. Cross-agent and cross-model sharing appears: DroidSpeak 2411.02820, KVCOMM 2510.12872, multi-adapter reuse with Activated LoRA 2512.17910. Continuum (arXiv:2511.02230) retains KV across tool calls with a time-to-live. LMCache (arXiv:2510.09665; general serving layer, `[contrast]`) becomes a shared KV layer under vLLM and SGLang.

**2026: agent-native cache management.** The work divides into five lines.
- *Eviction redesigned for agents*: Penelope 2611.00391, RR-Evict 2609.32278, MemDecay 2607.10582, CacheScout 2608.14624, PBKV 2605.06472, PACE 2611.10240.
- *Harness semantics enter the engine*: KVTether 2609.39819, HEAR 2610.06597, Contexture 2611.26980, MORTIS 2611.08638, Evolving Infra 2611.12304.
- *Agents edit their cache directly*: Cache Engineering/AKV 2610.28577, Leyline 2606.01065.
- *Memory-unit KV reuse*: AgentKVShift 2607.21604, HeMeR 2611.16487.
- *Stability and characterization*: TraceLab 2606.30560, AgentSysBench 2608.15127, metastable prefix-cache collapse 2611.13412 and 2611.08902, robot-fleet KV thrashing 2611.01404.

### 3.2 Classification of mainstream methods (the brief's six techniques)

| # | Technique | Key idea | Representative work (arXiv / DOI) | Agent-specific? |
|---|---|---|---|---|
| K1 | **Prefix cache reuse**, agent-tuned | Keep reusable prefixes (system prompt, tool definitions, history) resident; agent-aware eviction and prefetch | SGLang 2312.07104 (substrate); Penelope 2611.00391; RR-Evict 2609.32278 (P99 TTFT up to −75.4% vs LRU); KVFlow 2507.07400 (up to 2.19x vs SGLang hierarchical cache); CacheScout 2608.14624 (hit rate +10–18 points); PBKV 2605.06472; MORTIS 2611.08638; HiState 2610.41508; ThunderAgent 2602.13692 (program-aware scheduling of KV and tool assets, 1.5–3.6x serving throughput) | yes (substrate: partly) |
| K2 | **Cross-turn retention across tool pauses** | Do not evict KV while the agent waits on a tool; offload by idleness | InferCept 2402.01869; Continuum 2511.02230; MORI 2606.00866 (+64% throughput, −72% p90 TTFT); TokenCake 2510.18586 (latency up to −47.06%); client-side keepalive vs provider TTL 2607.19214 (post-pause cost up to 12.5x lower) | yes |
| K3 | **Lifecycle-aware cache management** | Engine-side use of message/region/plan lifecycle supplied by the harness | KVTether 2609.39819; MemDecay 2607.10582; PACE 2611.10240; HEAR 2610.06597; Contexture 2611.26980 (harness-side counterparts: C6/C9 in §1.2, e.g. TokenPilot 2606.17016, Self-GC 2607.00692) | yes |
| K4 | **Agent trajectory-specific optimization** | Cache operations that follow trajectory edits: rollback, drop, splice, fork, suffix reuse | Context-Folding KV rollback 2510.11967; Context Language Models' Suffix Cache Reuse, co-designed for CLM serving, 35% less server-side compute than standard SGLang at matched performance 2609.37725; Cache Engineering/AKV 2610.28577; Leyline 2606.01065; SmoothAgent 2607.00151 (TTFT up to 11.9x lower); Octopus fork/rewind/read_thread 2611.06956; ReFold 2610.07863 | yes |
| K5 | **Non-prefix, memory-unit and cross-agent reuse** | Reuse KV computed under a different prefix, memory grouping, agent or model, then correct or fuse it | AgentKVShift 2607.21604; KEEP 2602.23592; KVCOMM 2510.12872 (>70% reuse, up to 7.8x speedup); KVCMAS 2609.34060; LatentRemedy 2610.18014; DroidSpeak 2411.02820; TokenDance 2604.03143; LRAgent 2602.01053; Cache-to-Cache 2510.03215 (ICLR 2026; projects and fuses one model's KV into another's); LCGuard 2605.22786 (guards against sensitive content leaking through shared KV); LaMAR (ASE 2026, DOI 10.1145/3832783.3837423; agents in program repair share KV representations directly instead of text); `[contrast]` CacheBlend 2405.16444, EPIC 2410.15332 | yes (contrast rows: no) |
| K6 | **Semantic reuse** — *absent at the KV level*; existing systems cache plans or tool results only | Reuse at the level of plans or tool results, not KV | Agentic Plan Caching 2506.14852; tool-result caching (35.2% of redundant searches removed, AgentSysBench 2608.15127); workload-aware caching of intermediate results in multi-agent DAGs 2607.20495; `[contrast]` Intent-Aware Caching 2611.09715 | yes (response-level only) |
| K7 | **Quantized / compressed caching** | Store or share KV in low precision | PolyKV 2604.24971 (15 agents: 19.8 GB → 0.45 GB); persistent Q4 KV per agent 2603.04428; Q-KVComm 2512.17914 (5–6x compression between agents); AgentKVShift under 2- and 4-bit KV | partly |
| K8 | **Distributed / tiered caching** | Disaggregated storage, GPU–CPU–SSD tiers, cross-node transfer | DualPath 2602.21548 (SIGCOMM 2026; up to 1.87x offline and 1.96x average online throughput on production agentic workloads); Evolving Infra 2611.12304 (P95 TTFT up to 14x lower vs Dynamo); `[contrast]` LMCache 2510.09665; HiState SSD checkpoints 2610.41508; Penelope GPU–CPU tier; `[contrast]` Mooncake 2407.00079 | partly to yes |

No located paper performs *semantic* KV reuse, i.e., reusing KV across semantically equivalent but token-different agent states. The closest cases are non-prefix correction (K5), which still needs identical content, and response-level caches (K6).

### 3.3 The named systems and Continuum in detail (full text read)

#### 3.3.1 Penelope (arXiv:2611.00391)
*Core principle.* Engines evict from the **end** of cached sequences to preserve prefix sharing: vLLM frees a request's blocks from the tail and SGLang removes radix-tree leaves. Under causal attention the tail tokens are the **most expensive** to recompute, because each attends to the whole preceding history. Penelope keeps the shared prefix, evicts from the **head of the remaining history** and keeps the cached suffix. Returning requests recompute only the missing segments. Eviction, recomputation and a unified GPU–CPU cache are co-designed.
*Agent adaptation.* Agent requests are long: in TraceLab coding-agent traces the median request is ≈132K input tokens and 79% exceed 64K. Claude Code sessions share a ≈15.6K-token prefix. On Qwen3-8B (one H100), evicting 30% of cached tokens from position 2K rather than from the end speeds up the next request 1.14x at 8K and 2.93x at 128K.
*Results.* Versus SGLang on real agent traces with three Qwen3 sizes: mean TTFT up to −60% and job completion time up to −37% (GPU-only); up to −76% and −60% with the GPU–CPU tier.
*What it does not cover.* Which history is evicted is still chosen by recency (LRU over histories). Message semantics are not used, nor memory or harness signals.

#### 3.3.2 KVTether (arXiv:2609.39819)
*Core principle.* A **semantic gap** separates harness and serving stack. Context mutation, tool execution and subagent coordination make each message actively engaged, permanently discarded or temporarily unused. The storage layer (e.g., LMCache, MoonCake Store) sees only pages, prefixes and access events. KVTether traces semantic primitives in harnesses, maps message lifecycle to KV lifecycle states (the paper names them Active, Suspended and Discarded), reclaims discarded KV first, and protects suspended KV that awaits reuse.
*Evidence of the problem* (two production traces from a cloud provider plus an agent benchmark): zombie KV, for example the discarded history and the one-shot compaction context after a compaction subagent runs, occupies up to 36.3% of LMCache's capacity. 71.0–95.0% of LRU evictions are "wrong-direction": admitted KV is needed later than the KV it displaces, because fresh KV often waits on a tool. Realized hit ratios are 28.1% (LMCache) and 39.8% (MORI) against an 82.8% theoretical maximum, and prefill is 37.6% and 34.6% of execution time.
*Results.* End-to-end latency up to 26.3% lower than LMCache and 17.4% lower than MORI (averages in the paper body: 16.5% and 12.4%); estimated task cost 40.0% and 33.2% lower on average.
*What it does not cover.* Lifecycle comes from the conversation only. Long-term memory, cross-session reuse and deletion semantics are not modelled.

#### 3.3.3 AgentKVShift (arXiv:2607.21604)
*Core principle.* Agentic memory systems (e.g., A-MEM) curate retrieved units with LLM-generated metadata, and every retrieval re-encodes these units, which dominates prefill. Training-free reuse methods built for RAG (CacheBlend, ProphetKV) choose which tokens to recompute and leave the rest stale; they degrade on structured memories. Its baselines CacheBlend and ProphetKV (arXiv:2602.02579) are RAG methods `[contrast]`. AgentKVShift observes that the per-memory reuse residual decomposes into a **shared memory-level offset plus small token-wise fluctuations**. It estimates the offset from a small probe set and corrects every reused token, including the ones it does not recompute.
*Results.* On LoCoMo and AMA-Bench across four LLMs (3B–32B), near full-recompute quality while refreshing 10–30% of the cache. Prior methods need 45–55% refresh for the same level, up to 5x more recompute. Prefill is 2–3.5x faster than no reuse on one A100, and it composes with 2- and 4-bit KV quantization (>2x the F1 of prior reuse methods).
*What it does not cover.* Memory-unit KV is reused per retrieval. Cache residency, invalidation when the memory unit is updated, and engine integration are not part of the method.

#### 3.3.4 Cache Engineering / AKV (arXiv:2610.28577)
*Core principle.* Instead of *context* engineering, which rewrites the trajectory and forces re-prefill of retained context, agents edit their **active KV cache** directly with three operations: append; drop (exclude selected KV from future attention); and repos (re-rotate retained keys' RoPE positions so position indices stay bounded without re-prefill). The authors identify **history dependence** as the serving challenge: the same token sequence can yield different cache states under different operation sequences, so prefix matching alone is not a correct reuse criterion. The AKV engine keeps a stateless API for clients but serves statefully internally, with an extended radix tree, drop-aware eviction, segment-batch attention and restoration of evicted states in one prefill pass.
*Motivating numbers* (GPT-OSS-120B, first 100 BrowseComp-Plus tasks): trimming to the latest 12 rounds of tool responses costs 1.85x the full-context baseline; summarization at a 48K threshold cuts cost by about 7% but loses 5 accuracy points. Older tokens and tool responses receive less attention, which motivates a tool-response rolling-drop policy.
*Results.* Rolling drop improves average benchmark scores by 1.7 points and reduces cost by 27.7% versus threshold-triggered summarization. AKV gives up to 1.2x output throughput and 1.5x faster P95 request latency. Recursive self-improvement of cache policies cuts cost by a further 7.1% over the expert design. The authors note that retained KV may still carry information from the dropped history that was used to compute it.
*What it does not cover.* Drop is attention exclusion within a trajectory. Cross-session memory, and guarantees about what dropped content may still influence, are outside its scope.

#### 3.3.5 Continuum (arXiv:2511.02230)
Engines evict finished requests' KV when other requests wait, which breaks reuse across tool pauses. Continuum pins a tool-calling request's KV in GPU memory for a **time-to-live** set from the reload cost and the queueing delay that eviction would cause, evicts on expiry (robust to unpredictable tool durations) and uses program-level FCFS. The abstract reports average job-completion-time gains of over 8x on SWE-Bench, BFCL and OpenHands with Llama-3.1 8B/70B, Gemma-3 12B and GLM-4.5 355B. In the paper body, 8.18x is the real SWE-agent run on the authors' internal H100 testbed, and emulated workloads show 1.12–3.66x delay reduction.

### 3.4 Technical advantages and disadvantages

| Technique | Advantages | Disadvantages (with evidence) |
|---|---|---|
| K1 prefix reuse | Exact; supported by mainstream engines; large hit rates when prefixes are stable (Octopus 2611.06956 reports 89.6% KV hit rate with fork-based sharing) | Fragile under edits: context truncation can halve the prefix hit ratio (LMCache 2510.09665, `[contrast]`); burst-induced metastable collapse to ≈10% hit ratio (2611.13412) or zero hits (2611.08902) |
| K2 retention across pauses | Directly targets tool-call idle time; large JCT gains (Continuum) | Needs tool-duration estimates or idleness proxies (MORI); pinned KV competes with batching (TOPAS 2608.25523) |
| K3 lifecycle-aware | Uses semantics the engine cannot infer (KVTether, MemDecay: system-token half-lives 148–189 decoding steps vs 14–16 for scratchpad tokens) | Each system defines its own signals and interface; HEAR proposes a protocol, but no shared lifecycle model exists |
| K4 trajectory operations | Turns context edits into cache edits (AKV 2610.28577; Leyline 2606.01065: replay cache-hit +11.2 points, latency −241 ms) | History-dependent states complicate reuse and correctness; RoPE re-rotation and splice seams can drift (Nexus 2608.20397 measures this) |
| K5 non-prefix / cross-agent | Large reuse in multi-agent settings (KVCOMM 2510.12872: >70% reuse) | Approximate: naive reuse under conflicting tasks drops quality by up to 90% (LatentRemedy 2610.18014); corrections are model-specific |
| K6 semantic (response-level) | Skips whole LLM calls (Agentic Plan Caching 2506.14852: −50.31% cost) | Not KV reuse; correctness depends on matching and on external data staying the same |
| K7 quantized | Fits more agent contexts (persistent Q4 KV 2603.04428: 4x more than FP16) | Quality loss is model-dependent (same paper: perplexity −0.7% to +3.0%) |
| K8 distributed / tiered | Capacity beyond HBM; production-scale throughput gains (DualPath; Evolving Infra) | Transfer I/O becomes the bottleneck (DualPath's premise); tier decisions lack task semantics unless fed by the harness |

### 3.5 Core shortcomings (the brief's six)

1. **The hierarchical structure of agent memory is not represented.** Engines see token sequences split into a reusable prefix and an opaque suffix. MORTIS names this "intra-prompt heterogeneity" (2611.08638). Agent context regions differ by an order of magnitude in useful lifetime (MemDecay), and retrieved memory units are re-encoded on every retrieval (AgentKVShift). Only MemOS (outside a serving engine), KEEP (inside vLLM) and HeMeR (HF Transformers) give memory tiers a KV representation, and the last two do so for a single embodied agent.
2. **Cache redundancy and invalidation in multi-turn reasoning.** Zombie KV takes up to 36.3% of cache capacity (KVTether 2609.39819). Multi-agent All-Gather rounds duplicate KV, which TokenDance (2604.03143) compresses 11–17x. Per-agent copies of a shared 4K context take 19.8 GB for 15 agents before sharing (PolyKV 2604.24971). Production harnesses re-prefill on every edit (Leyline 2606.01065).
3. **Cache misalignment caused by dynamic tool invocation.** Tool pauses trigger eviction of KV that will be reused (InferCept 2402.01869; Continuum 2511.02230; MORI 2606.00866). Recently produced KV often waits on tools, which makes 71–95% of LRU evictions wrong-direction (KVTether 2609.39819). Changing tool definitions invalidates the cached prefix (2601.06007). Splicing precompiled tool-schema KV into a live context needs RoPE seam repair, with gains of 1.1–1.7x TTFT at moderate depth and parity at deep context (Nexus 2608.20397).
4. **Low cache reuse in long-horizon tasks.** Realized hit ratios are 28.1–39.8% against an 82.8% maximum (KVTether 2609.39819). TraceLab reports "high but imperfect prefix cache hit rates" over ≈4,300 coding-agent sessions (2606.30560). Closed-loop agent sessions can lock into an all-miss regime after a burst (2611.08902). Long-horizon agents also fail with the needed tokens resident in cache, because their rotary distance to the query grows: PACE (Planner-Aware Context Engine) passes 97% of tests at 100K tokens versus 42% for H2O (2306.14048) and 3% for SnapKV (2404.14469), two general eviction methods `[contrast]`, under the same 2,048-token budget (2611.10240).
5. **Invalid recomputation caused by context iteration.** Any summarization, trim or edit invalidates the suffix KV: trim costs 1.85x full context (AKV 2610.28577), and context transformations force blocking re-prefill (SmoothAgent 2607.00151). Tail-first eviction discards the most expensive tokens (Penelope 2611.00391: 2.93x next-request speedup at 128K when evicting from the head instead).
6. **Cache management is decoupled from agent memory.** No engine exposes a general API through which a memory write, consolidation or deletion updates or invalidates the corresponding KV. KEEP's vLLM interfaces (e.g., loading a memory's KV by memory id) and HeMeR's reconciliation handle memory *updates* for one embodied agent; neither defines deletion. AgentKVShift reuses memory KV per retrieval but does not manage residency or staleness. MemOS migrates memory into KV outside a serving engine. KV retained across a logical abort breaks rollback consistency (§4.3). Even KV used *as* memory (BIO-MEMART, persistent Q4 KV) has no lifecycle beyond store-and-reload.

---

## 4. Cross-cutting analysis: how context, memory and KV cache couple

### 4.1 A coupling model

Write **C** for the context layer (what the harness puts in the prompt), **M** for the memory layer (long-term and cross-session stores, consolidation, forgetting, parametric or latent memory) and **K** for the engine's KV cache. Five coupling channels recur in the literature:

| Channel | Mechanism | Evidence |
|---|---|---|
| **C → K** (edits invalidate cache) | Any change to the prompt prefix discards the KV after the edit point | Trim costs 1.85x full context (AKV 2610.28577); summarizer calls get little cache reuse (2508.21433); transformations force re-prefill (SmoothAgent 2607.00151); pruning causes prefix mismatch (TokenPilot 2606.17016); changing tool definitions invalidates the prefix (2601.06007) |
| **K → C** (cache economics should shape context policy) | The cost of a context policy depends on cache state, which context managers do not see | Fewer tokens can mean 20–80% longer runs (2609.32961); Contexture: "existing context-reduction methods lack global cache-state visibility, while runtime KV managers lack tool-execution information" (2611.26980); model-driven edits get cheaper with KV reuse of the unchanged suffix (2611.34147) |
| **M → C** (retrieval and updates enter the prompt) | Retrieved memory is injected as text; memory tools edit the context | AgeMem RETRIEVE/SUMMARY/FILTER (2601.01885); MemGPT paging (2310.08560); StateLM memory tools (2602.12108) |
| **M → K** (memory reaches the engine only by re-encoding) | Every retrieval is prefilled again; updates make cached encodings stale | AgentKVShift (2607.21604); MemOS KV injection (2507.03724); HeMeR reconciliation (2611.16487); a memory tier's KV cost with no detectable accuracy benefit (2610.07782) |
| **K → M** (the cache acts as an ungoverned implicit memory) | Retained KV keeps influencing behaviour after the application believes content is gone | Rollback consistency fails (2608.15939); retained KV "may also preserve information from dropped history" (AKV 2610.28577); forgetting not honored end to end (Bemula 2610.18052) |

### 4.2 What existing work couples — full-text check of the closest candidates

Pairwise coupling is common and growing fast in 2026. **C–K**: KVTether, Cache Engineering/AKV, Leyline, HEAR, Contexture, CacheScout, MORTIS, Evolving Infra, TokenPilot, SmoothAgent, ReFold, Self-GC, Context-Folding's KV rollback, Context Language Models' Suffix Cache Reuse (2609.37725), model-driven compaction with suffix KV reuse (2611.34147), PACE, MemDecay. **M–K**: MemOS, AgentKVShift, KEEP, HeMeR, LiveMem, MemT-1.0, SMem `[contrast]`, BIO-MEMART, MSA, auditable deletion. **C–M**: AgeMem, MemGPT, CAT, ACM, Scroll, StateLM, CoMem.

The candidates closest to a three-layer design were checked in full text for three properties:

| System | Memory persists across sessions? | Memory write/delete changes KV? | Harness context edit changes KV? |
|---|---|---|---|
| **Octopus** (arXiv:2611.06956) — co-designed serving runtime, GPU memory manager and RL framework | **No.** Its limitations section states "mounted KV pages are reclaimed at episode end"; cross-episode memory banks are future work | n/a (memory = in-episode recurrent state and KV cursors) | **Yes**, described and evaluated: fork/rewind/read_thread over a KV DAG replace flat context edits (89.6% KV hit rate) |
| **HeMeR** (arXiv:2611.16487) | Within a task's decision sequence; chunks carry persistent IDs | **Yes**, described and evaluated: KV ranges reconciled on memory insert/evict/reorder (per-step time 2.94 s → 1.87 s vs MemRL 2601.03192). Evaluated on PyTorch + HF Transformers + PEFT, not a shared serving engine | Not addressed; concurrent multi-agent memory/KV consistency is left open by the authors |
| **KEEP** (arXiv:2602.23592; DAC 2026) | Embodied planning memory within a task | **Yes**: memory kept as KV inside vLLM; mixed-granularity memory groups and selective cross-group recomputation limit recomputation when memory changes | Not addressed |
| **AgentInfer** (arXiv:2512.18337) | Cross-session memory is used only for speculative-decoding drafts (AgentSAM), not for KV | Not described | **Yes**: AgentCompress computes the KV of the reconstructed (summarized) context asynchronously before it takes effect, "to avoid KV (re-)computation cost due to prefix changes"; AgentSched is KV-aware scheduling |
| **MemOS** (arXiv:2507.03724) | Yes | **Described** (promotion of hot plaintext to KV, demotion of under-used KV); **evaluated** only as KV injection in HF Transformers with memory pre-cached | Not addressed |
| **HEAR** (2610.06597), **KVTether** (2609.39819), **AKV** (2610.28577), **Leyline** (2606.01065), **Contexture** (2611.26980) | Not addressed | Not addressed | **Yes** (each one's core contribution) |

### 4.3 Shared deficiencies across the three layers

- **D1 — No shared object identity.** Context items are messages and tool spans, memory items are notes, facts or chunks, and KV blocks are token pages. The mappings exist only across single boundaries: message → KV state (KVTether), memory chunk ID → KV range (HeMeR), typed prompt component → reuse lifetime (MORTIS). No located design carries one identity from a context object through its memory record to its KV pages.
- **D2 — No shared lifecycle.** Each layer has its own states: MemOS's Generated/Activated/Merged/Archived; KVTether's Active/Suspended/Discarded; Self-GC's recoverable sidecars and safe commit boundaries (2607.00692); CWL's typed episodes (2606.11213); AMV-L's utility tiers (2603.04443). Transitions in one layer do not propagate. For example, a compaction that makes history dead in the harness leaves zombie KV in the engine (up to 36.3% of capacity, KVTether 2609.39819).
- **D3 — No cross-layer consistency guarantee.** A transcript-level rollback does not compose with retained KV: retained KV alone flips a protected effect in 25 of 63 audited cells, with attacker tokens absent from the served request in all 63; rebuilding the cache, or transaction-local cache restoration, closes every cell (arXiv:2608.15939). Identical token sequences can have different KV states under different cache-operation histories (AKV). Forget requests fail end to end in memory systems (≤1.5% pass, Bemula 2610.18052), and deletion from addressable memory remains detectable (2607.27539). Consistency is defined, if at all, within one layer.
- **D4 — Weak "keep" signals everywhere.** Recency and attention magnitude are the dominant retention signals at every layer (the rate–distortion framing of arXiv:2607.08032, `[non-original]`, makes this argument). The primary evidence: LRU evicts in the wrong direction 71–95% of the time (KVTether 2609.39819); keeping over 99% of needed tokens resident still fails late steps because of positional distance (PACE 2611.10240: accuracy 93% → 64% as the definition–use gap grows from 2K to 90K tokens); naive eviction of a plan exchange cuts success from 56.7% to 22.0% (2606.22953). Signals that work are semantic: planner-declared future reads (PACE), harness lifecycle (KVTether), workflow position (KVFlow, CacheScout), tool supersession (Contexture).
- **D5 — Position encoding couples every reuse decision.** Re-using or editing KV at a new position needs RoPE handling at every layer: AKV's repos, Leyline's closed-form rotation correction, PACE's bounded positions, HeMeR's RoPE remapping, and Nexus's seam drift (2608.20397). The `[contrast]` EPIC finds an attention-sink effect at every reused document boundary (2410.15332). Memory and context designs that ignore positions push this cost into the engine.
- **D6 — Evaluation silos.** Among the benchmarks located here, none fixes one budget across prompt tokens, memory and KV capacity: LOCA-bench (2602.07962) varies context only; MemoryAgentBench (2507.05257) and LongMemEval-V2 (2605.12493) score memory only; TraceLab (2606.30560) and AgentSysBench (2608.15127) characterize serving only. The `[non-original]` rate–distortion survey 2607.08032 makes the same observation. Memory ablations on single-question benchmarks cannot detect benefit (2610.07782). Context compression is still reported mainly in tokens, which mispredicts latency and cost (2609.32961). KV-serving papers rarely report task success under memory or context policies (exceptions: AKV, Contexture, Leyline).

### 4.4 The integration claim, stated with its scope

The claim is split into two narrower, separately falsifiable statements. Both are about the ≈190 verified 2023–2026 papers located by this survey (searches of 2026-11-28; Semantic Scholar unavailable).

**Claim 1 — joint governance in a serving engine.** No located work governs (a) harness context edits, (b) cross-session memory writes and consolidation, and (c) engine KV retention, eviction and reuse through one shared object model and lifecycle, *and* evaluates it inside a shared, multi-tenant serving engine on agent workloads. Closest: Octopus (engine-level C–K with in-episode memory only), AgentInfer (C–K pre-computation; memory used for drafting, not KV), MemOS (M–K by design, KV path evaluated in HF Transformers), KEEP (M–K implemented inside vLLM, evaluated on one A6000 per model for single-agent embodied planning, with no reported multi-tenant or concurrent serving) and HeMeR (M–K on HF Transformers), both without a harness context-edit model or deletion semantics.

**Claim 2 — cross-layer deletion and rollback consistency.** No located work guarantees that a forget or rollback reaches the transcript, the memory store *and* every KV span computed from the removed content. Closest: transaction-local cache restoration for rollback (C–K only, 2608.15939); auditable deletion of in-model K/V rows (2607.27539, where deletion stays detectable); ChronoMem memory versioning (2607.27773, no KV); SMem's exact block deletion (2609.32395), which is a custom cross-attention architecture evaluated on language modelling and needle retrieval, not on agents or a serving engine.

**Positioning.** The rate–distortion survey 2607.08032 `[non-original]` unifies compaction across KV, prompts, architectural state and agent memory as one retain-or-discard objective. The claims here concern system integration and correctness, not a shared optimization objective.

**What this claim does *not* say.** Integration work exists and is accelerating. Pairwise C–K co-design is now a recognisable research line (§4.2). There are partial three-layer systems: Octopus integrates context and KV with in-episode memory under RL; AgentInfer links context compression to KV pre-computation and uses memory for speculative drafting; MemOS integrates memory with KV by design but evaluates the KV path outside a serving engine; HeMeR and KEEP integrate memory updates with KV for single embodied agents. The gap is therefore not "nobody connects the layers". It is that **the connections are pairwise, use incompatible object models and lifecycles, and give no cross-layer correctness guarantees**. D1–D6 and the failures they cause (zombie KV, wrong-direction eviction, rollback inconsistency, unhonored forgetting, re-encoding cost) are documented above.

---

## 5. Consolidated pain points

| # | Pain point | Layer(s) | Strongest evidence (arXiv / DOI) |
|---|---|---|---|
| P1 | Context edits throw away reusable KV, so context saving ≠ cost saving | C→K | 2610.28577 (trim 1.85x cost); 2609.32961 (1/3 tokens, 20–80% longer); 2508.21433 |
| P2 | Context managers are blind to cache state; cache managers are blind to context semantics | C↔K | 2611.26980; 2609.39819; 2610.06597 |
| P3 | Dead content stays resident (zombie KV) and live content waiting on tools is evicted | K | 2609.39819 (36.3%; 71–95% wrong-direction) |
| P4 | Tool calls break cache continuity: pauses, changing tool definitions, schema splicing | C, K | 2511.02230; 2402.01869; 2601.06007; 2608.20397 |
| P5 | Memory retrieval is re-encoded on every use; engine-resident KV-form memory exists only for single embodied agents, without deletion or multi-tenant governance | M→K | 2607.21604; 2507.03724; 2602.23592; 2611.16487 |
| P6 | Memory updates and deletions do not propagate to cached state; forgetting fails end to end | M→K, K→M | 2610.18052 (≤1.5%); 2607.27539; 2611.16487 (limitation) |
| P7 | Retained KV violates logical rollback and acts as ungoverned memory | K→C, K→M | 2608.15939 (25/63) |
| P8 | Recency/attention-based retention fails at long horizons; resident ≠ retrievable | C, M, K | 2611.10240; 2606.22953; 2609.39819 |
| P9 | Irreversible compression and fragmentation of long trajectories | C | 2510.24699; 2505.06120 `[contrast]`; 2606.22953 |
| P10 | Prefix-cache reuse is unstable under agent load (metastable collapse) and low on long-horizon traces | K | 2611.13412; 2611.08902; 2606.30560; 2609.39819 (28.1–39.8% vs 82.8%) |
| P11 | Tool-returned content dominates context volume and can mislead; contamination is unmeasured beyond volume | C | 2611.26980 (64% superseded); 2610.26836; 2610.20633 (thin) |
| P12 | Benchmarks measure one layer at a time and miss memory benefit, latency and correctness | all | 2607.08032 `[non-original]`; 2610.07782; 2609.32961 |

---

## 6. Summary table of technical gaps

| ID | Gap | Evidence it matters | Closest existing work | What is missing |
|---|---|---|---|---|
| **G1** | Unified object model across context, memory and KV | P2, P3, D1 | KVTether (message → KV); HeMeR (chunk ID → KV range); KEEP (memory groups → KV); MemOS MemCube metadata; MORTIS typed components | One ID and dependency graph spanning harness objects, memory records and KV pages |
| **G2** | Shared cross-layer lifecycle with propagation | P3, P6, D2 | MemOS lifecycle states; KVTether states; Self-GC sidecars; HEAR protocol | Lifecycle transitions (dead, suspended, consolidated, deleted) propagated across all three layers |
| **G3** | Cross-layer consistency and deletion guarantees | P6, P7, D3 | Transaction-local cache restoration (2608.15939); SMem exact block deletion (2609.32395); ChronoMem versioning (2607.27773) | Transactional semantics: a rollback or forget is complete only when the transcript, the memory store and the KV state all reflect it, and this is verified by audit |
| **G4** | Memory-tier-aware KV residency inside a shared serving engine | P5, P8, §3.5.1 | MemOS (outside engine); AgentKVShift (per-retrieval reuse); KEEP (inside vLLM, single embodied agent); HeMeR (embodied, HF Transformers) | Hot memory units kept as engine-resident, position-independent KV with staleness tracking under multi-tenant pressure |
| **G5** | Edit-as-cache-operation for *both* context edits and memory updates | P1, P4 | AKV drop/repos; Leyline directives; Context-Folding rollback; SmoothAgent lookahead | One operation set covering memory write/update/delete as well as context trims, with history-aware reuse matching |
| **G6** | Semantic, plan-aware retention signals in place of recency | P8, D4 | PACE planner hints; KVFlow/CacheScout/PBKV workflow prediction; MemDecay regions | A shared "future-use" signal produced by the agent and consumed by context, memory and KV policies alike |
| **G7** | Cache-aware context and memory policies (cost-model in the loop) | P1, P2, K→C | ReFold; TokenPilot; Contexture; Don't Break the Cache | Context and memory policies that optimize measured TTFT/JCT and hit ratio, not token counts |
| **G8** | Scheduling memory maintenance in tool-idle windows | P4, §2.5.5 | MORI/Continuum (idle windows for KV); LightMem (offline sleep-time consolidation) | Consolidation, KV re-encoding of updated memory, and prefetch placed into tool waits by the engine |
| **G9** | Semantic (non-identical) KV reuse and cross-task migration for agents | §3.2 K5–K6, P5 | KVCOMM/KVCMAS/LatentRemedy (identical content, different prefix); Cache-to-Cache (cross-model KV fusion); Plan Caching (response-level) | Reuse of KV across semantically equivalent but token-different states; cross-task KV migration with quality bounds |
| **G10** | Stability under agent load | P10 | KV budgeter (2611.13412); session cap (2611.08902); TOPAS | Admission and budgeting that account for memory and context policies, not just KV demand |
| **G11** | Memory-native models with servable, deletable state | §2.5.6, P6 | LiveMem; MemT-1.0; HiState checkpoints; Octopus rewind of recurrent checkpoints (episode-scoped) | Prefix reuse, rollback and deletion for intrinsic memory states in a serving engine |
| **G12** | Cross-layer benchmark | P12, D6 | LOCA-bench (context); MemoryAgentBench/LongMemEval-V2 (memory); TraceLab/AgentSysBench (serving) | One benchmark with fixed budgets across C, M and K that scores task success, latency/cost **and** consistency (rollback/forget audits) |

---

## 7. Innovation entry points for a new Agent context–memory–cache framework

The entry points below are derived from the gaps. Each lists its building blocks, all mechanisms already demonstrated in the cited papers, and the open risk. They are design directions, not results.

### 7.1 Architecture: one object ledger across harness, memory service and engine

- **Entry point A1 — a Context-Memory-Cache Object Ledger (addresses G1, G2).** Every unit the agent handles (system prompt, tool definition, plan, observation, summary, memory record, skill) becomes a typed object with an ID, provenance, dependency edges and one lifecycle state. Each object has bindings to its text form, its memory record and its KV pages (span, positions, owning engine). *Building blocks*: KVTether's tracing of harness primitives into KV states; HeMeR's persistent chunk IDs mapped to KV ranges; MemOS MemCube metadata; Self-GC's indexed context objects; CWL's dependency-linked episodes. *Open risk*: the ledger's bookkeeping must stay off the critical path; KVTether and CacheScout both keep it there, but none of them covers memory objects.
- **Entry point A2 — a bidirectional harness–memory–engine protocol (G2, G7).** Extend HEAR's harness–engine contract with memory events (write, consolidate, delete, promote, demote) and engine feedback (residency, pressure, hit ratio, recompute cost per object). *Building blocks*: HEAR (2610.06597); Leyline directives; AKV's stateless-API/stateful-server split. *Open risk*: protocol adoption by engines and harnesses; HEAR shows the coordination pays off (median TTFT 2.23x lower on SCBench) but covers only C–K.
- **Entry point A3 — transactional cross-layer operations (G3).** Treat rollback, forget and consolidation as transactions over the ledger. A transaction commits only when the transcript, the memory store and the affected KV pages agree, with transaction-local KV restoration instead of a global flush. *Building blocks*: transaction-local cache restoration (2608.15939); ChronoMem snapshots; MemOS rollback design; SMem's exact block deletion as an architectural option. *Open risk*: audits (Bemula; auditable deletion) show that verification, not just mechanism, is needed.

### 7.2 Memory paradigm: KV-aware, lifecycle-governed tiered memory

- **Entry point B1 — multi-form memory units with cost-driven promotion (G4, G7).** Each memory unit can exist as text, as position-independent KV in the engine, or in parameters. Promotion and demotion are driven by measured engine cost and predicted reuse, not fixed heuristics. *Building blocks*: MemOS cross-type migration; AgentKVShift (2607.21604) residual correction for reusing memory-unit KV (10–30% refresh); persistent Q4 KV for capacity; RPMem for the parametric tier. *Open risk*: KV forms are model-specific and position-sensitive (D5), so cross-backbone transfer (RPMem's strength) is lost at the KV tier.
- **Entry point B2 — consolidation in tool-idle windows (G8).** Schedule consolidation, re-encoding of updated memory into KV, and prefetch of next-step memory during tool waits, which engines already detect (MORI, Continuum, TokenCake), in the spirit of LightMem's offline updates. *Open risk*: tool-duration unpredictability (Continuum's TTL robustness argument).
- **Entry point B3 — governed forgetting that reaches the cache (G3).** A forget request deletes the memory record, invalidates every KV page derived from it (including suffix KV computed with it in context), and logs an audit. *Building blocks*: ledger dependencies (A1); Leyline's prefix-trimmed re-prefill mode "for semantic forgetting"; retrieval admissibility checks (2610.07309).
- **Entry point B4 — memory-native state as a checkpointed tier (G11).** Treat intrinsic or recurrent memory states (LiveMem, MemT-1.0, hybrid-model recurrent layers) as ledger objects with checkpoints, so rollback restores a checkpoint (as Octopus's rewind does within an episode, and HiState does for hybrid prefixes) instead of replaying the whole history. *Open risk*: deletion from such states has no located solution; until one exists, content subject to deletion requests should be kept out of intrinsic state and in tiers with exact deletion (text, block-local KV as in SMem, or versioned KV).

### 7.3 Cache-reuse mechanism: lifecycle- and plan-aware, edit-native KV management

- **Entry point C1 — lifecycle-state eviction with a shared future-use signal (G6).** Reclaim objects that are dead in the ledger first. Protect suspended objects by predicted next use, combining the agent planner's declared future reads (PACE), workflow prediction (KVFlow, CacheScout, PBKV) and tool timing (Continuum, MORI). *Expected effect, per the evidence*: closing part of the 28.1–39.8% (realized) vs 82.8% (possible) hit-ratio gap measured by KVTether (2609.39819).
- **Entry point C2 — recompute-cost-aware placement (G4, G10).** Keep shared prefixes; when evicting within a history, evict the cheapest-to-recompute region first, i.e., the head after the shared prefix (Penelope), across GPU–CPU–SSD tiers (HiState, DualPath). Enforce a KV budget per active session to avoid metastable collapse (2611.13412, 2611.08902).
- **Entry point C3 — edit-native cache operations for context *and* memory (G5).** Generalize AKV's drop/repos and Leyline's splice so that context trims, folding returns (Context-Folding's KV rollback), memory writes and updates, and deletions (B3) all map to cache operations. For memory updates this means reconciling only the affected KV ranges (HeMeR; KEEP's memory groups). Unlike HeMeR, which leaves concurrency open, updates are applied to *versioned* ledger objects: a writer creates a new version, readers keep the version they started with, and old-version KV is reclaimed once no reader holds it. Reuse matching must account for operation history, not just token prefixes. Keep positions bounded (AKV repos, PACE) so long sessions stay retrievable. *Open risk*: approximation error of KV computed with since-dropped context (AKV's own caveat), which §7.4 bounds.

### 7.4 A design rule: approximate reuse versus strict deletion

Several mechanisms above reuse KV that was computed with content that has since been dropped, edited or evicted: Penelope keeps a suffix whose KV attended to the evicted head; AKV's drop keeps KV that may still carry the dropped history; non-prefix corrections (AgentKVShift, KVCOMM) approximate. This conflicts with A3/B3, which require a forget or rollback to leave no trace. The evidence resolves the conflict by *object class* rather than by choosing one side:

- **Taint tracking in the ledger.** Every KV span records which objects were in its attention context when it was computed (A1). Ordinary operation may reuse tainted KV approximately, which is where the efficiency gains reported for Penelope, AKV and AgentKVShift come from.
- **Strict objects.** Objects under a deletion request, a rollback or an access-control boundary (2610.07309; LCGuard 2605.22786 for shared KV) are *strict*. Committing a forget or rollback transaction invalidates or recomputes every span tainted by a strict object. 2608.15939 shows that rebuilding the cache, or restoring it transaction-locally, closes the leakage it measured, without a global flush.
- **Architectural escape hatch.** Block-local encoding (SMem 2609.32395) prevents taint from spreading across blocks by construction, at the cost of a custom architecture; it marks the boundary of what serving-side bookkeeping must otherwise provide.

### 7.5 Evaluation entry point

- **Entry point E1 — a cross-layer benchmark and audit suite (G12).** *Joint budget*: fix the context window W, the GPU (and CPU) KV capacity B_KV and the memory-store budget B_M (bytes and write calls) together, and compare systems at equal (W, B_KV, B_M) rather than at equal prompt tokens. *Workloads*: long-horizon, multi-session agent tasks with growing state (LOCA-bench style), environment experience (LongMemEval-V2 style) and concurrent sessions. *Metrics*: task success; cost as prefill tokens actually computed (including recomputation), TTFT/JCT and hit ratio; and **consistency audits**, namely the same-token/different-cache rollback audit of 2608.15939 and Bemula-style forget requests (2610.18052) whose targets must be absent from memory *and* from tainted KV. This is also how any framework built from §7.1–§7.4 should be judged.

### 7.6 Future work (speculative)

- **Toward semantic KV reuse (G9).** Extend non-prefix correction (KVCOMM anchors, KVCMAS low-rank deviations, LatentRemedy latent tokens, AgentKVShift offsets) from "same content, different prefix" to "equivalent content, different tokens", with an explicit quality check. No located work does this for agents. It is the most speculative entry point.

---

## 8. Conclusion

From 2023 to 2026, each of the three layers matured on its own. Context management moved from summarization to recoverable, agent-controlled, lifecycle-aware context. Memory moved from text logs to learned, governed, multi-form memory. KV reuse moved from chat-oriented prefix caching to agent-aware retention, eviction and cache editing. In 2026 the layers began to meet pairwise, most strongly between context and KV. The evidence also shows *why* pairwise coupling is not enough. Content discarded at one layer persists at another (zombie KV, rollback inconsistency, unhonored forgetting). Memory reaches the engine only by re-encoding. Every layer relies on weak retention signals. Positions couple every reuse decision. No benchmark measures the three together. These are the entry points (§7) for a framework that governs Agent context, memory and cache as one system.

---

## 9. References

Reading depth: **F** = full text (PDF) read in part, by the author or by the wiki-enrichment pass; **A** = arXiv abstract (and metadata) read. Role: *agent* = in-scope original research; *agent (dialogue-evaluated)* = agent-memory mechanism evaluated mainly on multi-session conversational benchmarks (§0.1); *substrate* = general engine that agent work builds on; *contrast* = non-agent baseline or architecture used for comparison; *non-original* = survey/position/framework/vision paper. Venue is given only where an arXiv comment or journal-ref, a proceedings DOI, the venue's own page or proceedings PDF URL, or the paper's camera-ready PDF states it; proceedings URLs and DOIs reported by OpenAlex count as the venue's own record; otherwise "arXiv preprint". Year is the arXiv submission year.

| ID | Short name | Title | First author | Year | Venue | Depth | Role |
|---|---|---|---|---|---|---|---|
| arXiv:2303.11366 | Reflexion | Reflexion: Language Agents with Verbal Reinforcement Learning | Shinn et al. | 2023 | arXiv preprint | A | agent |
| arXiv:2304.03442 | Generative Agents | Generative Agents: Interactive Simulacra of Human Behavior | Park et al. | 2023 | arXiv preprint | A | agent |
| arXiv:2305.10250 | MemoryBank | MemoryBank: Enhancing Large Language Models with Long-Term Memory | Zhong et al. | 2023 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2305.16291 | Voyager | Voyager: An Open-Ended Embodied Agent with Large Language Models | Wang et al. | 2023 | arXiv preprint | A | agent |
| arXiv:2306.14048 | H2O | H$_2$O: Heavy-Hitter Oracle for Efficient Generative Inference of Large Language Models | Zhang et al. | 2023 | arXiv preprint | A | contrast |
| arXiv:2308.10144 | ExpeL | ExpeL: LLM Agents Are Experiential Learners | Zhao et al. | 2023 | arXiv preprint | A | agent |
| arXiv:2309.02427 | CoALA | Cognitive Architectures for Language Agents | Sumers et al. | 2023 | arXiv preprint | A | non-original |
| arXiv:2310.08560 | MemGPT | MemGPT: Towards LLMs as Operating Systems | Packer et al. | 2023 | arXiv preprint | F | agent |
| arXiv:2311.04934 | Prompt Cache | Prompt Cache: Modular Attention Reuse for Low-Latency Inference | Gim et al. | 2023 | MLSys 2024 (arXiv comment) | A | contrast |
| arXiv:2312.05516 | Pensieve | Stateful Large Language Model Serving with Pensieve | Yu et al. | 2023 | arXiv preprint | A | contrast |
| arXiv:2312.07104 | SGLang | SGLang: Efficient Execution of Structured Language Model Programs | Zheng et al. | 2023 | arXiv preprint | A | substrate |
| arXiv:2402.01869 | InferCept | InferCept: Efficient Intercept Support for Augmented Large Language Model Inference | Abhyankar et al. | 2024 | arXiv preprint | A | agent |
| arXiv:2402.17753 | LoCoMo | Evaluating Very Long-Term Conversational Memory of LLM Agents | Maharana et al. | 2024 | arXiv preprint | A | contrast |
| arXiv:2403.19708 | CachedAttention | Cost-Efficient Large Language Model Serving for Multi-turn Conversations with CachedAttention | Gao et al. | 2024 | arXiv preprint | A | contrast |
| arXiv:2404.14469 | SnapKV | SnapKV: LLM Knows What You are Looking for Before Generation | Li et al. | 2024 | arXiv preprint | A | contrast |
| arXiv:2405.15793 | SWE-agent | SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering | Yang et al. | 2024 | arXiv preprint | A | agent |
| arXiv:2405.16444 | CacheBlend | CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion | Yao et al. | 2024 | arXiv preprint | A | contrast |
| arXiv:2405.19888 | Parrot | Parrot: Efficient Serving of LLM-based Applications with Semantic Variable | Lin et al. | 2024 | arXiv preprint | A | agent |
| arXiv:2406.00059 | Conveyor | Conveyor: Efficient Tool-aware LLM Serving with Tool Partial Execution | Xu et al. | 2024 | arXiv preprint | A | agent |
| arXiv:2407.00079 | Mooncake | Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving | Qin et al. | 2024 | arXiv preprint | A | contrast |
| arXiv:2409.07429 | AWM | Agent Workflow Memory | Wang et al. | 2024 | arXiv preprint | A | agent |
| arXiv:2409.15355 | Block-Attention | Block-Attention for Efficient Prefilling | Ma et al. | 2024 | arXiv preprint | A | contrast |
| arXiv:2410.10813 | LongMemEval | LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory | Wu et al. | 2024 | arXiv preprint | A | contrast |
| arXiv:2410.15332 | EPIC | EPIC: Efficient Position-Independent Caching for Serving Large Language Models | Hu et al. | 2024 | arXiv preprint | A | contrast |
| arXiv:2411.02820 | DroidSpeak | DroidSpeak: KV Cache Sharing for Cross-LLM Communication and Multi-LLM Serving | Liu et al. | 2024 | arXiv preprint | A | agent |
| arXiv:2501.13956 | Zep | Zep: A Temporal Knowledge Graph Architecture for Agent Memory | Rasmussen et al. | 2025 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2502.06975 | Position | Position: Episodic Memory is the Missing Piece for Long-Term LLM Agents | Pink et al. | 2025 | arXiv preprint | A | non-original |
| arXiv:2502.12110 | A-MEM | A-MEM: Agentic Memory for LLM Agents | Xu et al. | 2025 | NeurIPS 2025, DOI 10.52202/085713-0593 | F | agent (dialogue-evaluated) |
| arXiv:2502.13965 | Autellix | Autellix: An Efficient Serving Engine for LLM Agents as General Programs | Luo et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2502.16002 | KVLink | KVLink: Accelerating Large Language Models via Efficient KV Cache Reuse | Yang et al. | 2025 | arXiv preprint | A | contrast |
| arXiv:2504.07952 | Dynamic Cheatsheet | Dynamic Cheatsheet: Test-Time Learning with Adaptive Memory | Suzgun et al. | 2025 | arXiv preprint | A | contrast |
| arXiv:2504.19413 | Mem0 | Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory | Chhikara et al. | 2025 | arXiv preprint | F | agent (dialogue-evaluated) |
| arXiv:2505.06120 | Lost in multi-turn conversation | LLMs Get Lost In Multi-Turn Conversation | Laban et al. | 2025 | ICLR 2026 (venue page) | A | contrast |
| arXiv:2505.22101 | MemOS (vision paper) | MemOS: An Operating System for Memory-Augmented Generation (MAG) in Large Language Models | Li et al. | 2025 | arXiv preprint | A | non-original |
| arXiv:2506.06326 | MemoryOS | Memory OS of AI Agent | Kang et al. | 2025 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2506.07398 | G-Memory | G-Memory: Tracing Hierarchical Memory for Multi-Agent Systems | Zhang et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2506.14852 | Agentic Plan Caching | Agentic Plan Caching: Test-Time Memory for Fast and Cost-Efficient LLM Agents | Zhang et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2506.15841 | MEM1 | MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents | Zhou et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2507.02259 | MemAgent (long-context RL) | MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent | Yu et al. | 2025 | ICLR 2026 (arXiv journal-ref) | A | contrast |
| arXiv:2507.03724 | MemOS | MemOS: A Memory OS for AI System | Li et al. | 2025 | arXiv preprint | F | agent (dialogue-evaluated) |
| arXiv:2507.05257 | MemoryAgentBench | Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions | Hu et al. | 2025 | ICLR 2026 (proceedings.iclr.cc) | A | agent |
| arXiv:2507.07400 | KVFlow | KVFlow: Efficient Prefix Caching for Accelerating LLM-Based Multi-Agent Workflows | Pan et al. | 2025 | NeurIPS 2025, DOI 10.52202/085713-4208 | A | agent |
| arXiv:2507.07957 | MIRIX | MIRIX: Multi-Agent Memory System for LLM-Based Agents | Wang et al. | 2025 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2507.22925 | H-MEM | Hierarchical Memory for High-Efficiency Long-Term Reasoning in LLM Agents | Sun et al. | 2025 | EACL 2026, DOI 10.18653/v1/2026.eacl-long.15 | A | agent (dialogue-evaluated) |
| arXiv:2508.06433 | Memp | Memp: Exploring Agent Procedural Memory | Fang et al. | 2025 | Findings of ACL 2026, DOI 10.18653/v1/2026.findings-acl.866 | A | agent |
| arXiv:2508.19828 | Memory-R1 | Memory-R1: Enhancing Large Language Model Agents to Manage and Utilize Memories via Reinforcement Learning | Yan et al. | 2025 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2508.21433 | The Complexity Trap | The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management | Lindenbauer et al. | 2025 | NeurIPS 2025 (venue page) | F | agent |
| arXiv:2509.13313 | ReSum | ReSum: Unlocking Long-Horizon Search Intelligence via Context Summarization | Wu et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2509.23586 | AgentDiet | Reducing Cost of LLM Agents with Trajectory Reduction | Xiao et al. | 2025 | FSE 2026 (arXiv comment) | A | agent |
| arXiv:2509.25140 | ReasoningBank | ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory | Ouyang et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2509.25911 | Mem-α | Mem-α: Learning Memory Construction via Reinforcement Learning | Wang et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2510.00615 | ACON | ACON: Optimizing Context Compression for Long-horizon LLM Agents | Kang et al. | 2025 | ICML 2026 (PMLR 306; paper PDF) | F | agent |
| arXiv:2510.03215 | Cache-to-Cache | Cache-to-Cache: Direct Semantic Communication Between Large Language Models | Fu et al. | 2025 | ICLR 2026 (arXiv comment) | A | agent |
| arXiv:2510.04618 | Agentic Context Engineering | Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models | Zhang et al. | 2025 | ICLR 2026 (proceedings.iclr.cc) | A | agent |
| arXiv:2510.04851 | LEGOMem | LEGOMem: Modular Procedural Memory for Multi-agent LLM Systems for Workflow Automation | Han et al. | 2025 | AAMAS 2026, DOI 10.65109/vlua1303 | A | agent |
| arXiv:2510.06727 | SUPO | Scaling LLM Multi-turn RL with End-to-end Summarization-based Context Management | Lu et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2510.08276 | DeepMiner (dynamic context window) | Beyond Turn Limits: Training Deep Search Agents with Dynamic Context Window | Tang et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2510.09665 | LMCache | LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference | Liu et al. | 2025 | arXiv preprint | A | contrast |
| arXiv:2510.11967 | Context-Folding (FoldGRPO) | Scaling Long-Horizon LLM Agent via Context-Folding | Sun et al. | 2025 | ICML 2026 (PMLR v306 proceedings PDF) | F | agent |
| arXiv:2510.12872 | KVCOMM | KVCOMM: Online Cross-context KV-cache Communication for Efficient LLM-based Multi-agent Systems | Ye et al. | 2025 | NeurIPS 2025, DOI 10.52202/085713-0605 | A | agent |
| arXiv:2510.18586 | TokenCake | TokenCake: A KV-Cache-centric Serving Framework for LLM-based Multi-Agent Applications | Bian et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2510.18866 | LightMem | LightMem: Lightweight and Efficient Memory-Augmented Generation | Fang et al. | 2025 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2510.24699 | AgentFold | AgentFold: Long-Horizon Web Agents with Proactive Context Management | Ye et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2511.02230 | Continuum | Continuum: Efficient and Robust Multi-Turn LLM Agent Scheduling with KV Cache Time-to-Live | Li et al. | 2025 | arXiv preprint | F | agent |
| arXiv:2511.22729 | Context-window overflow (memory pointers) | Solving Context Window Overflow in AI Agents | Labate et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2512.16970 | PAACE | PAACE: A Plan-Aware Automated Agent Context Engineering Framework | Yuksel et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2512.17910 | aLoRA cross-model KV reuse | Efficient Multi-Adapter LLM Serving via Cross-Model KV-Cache Reuse with Activated LoRA | Li et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2512.17914 | Q-KVComm | Q-KVComm: Efficient Multi-Agent Communication Via Adaptive KV Cache Compression | Kriuk et al. | 2025 | ICMSCI 2026, DOI 10.1109/icmsci67830.2026.11469367 | A | agent |
| arXiv:2512.18337 | AgentInfer | Towards Efficient Agents: A Co-Design of Inference Architecture and System | Lin et al. | 2025 | arXiv preprint | F | agent |
| arXiv:2512.18950 | Hierarchical procedural memory (Bayesian) | Learning Hierarchical Procedural Memory for LLM Agents through Bayesian Selection and Contrastive Refinement | Forouzandeh et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2512.22087 | CAT / SWE-Compressor | Context as a Tool: Context Management for Long-Horizon SWE-Agents | Liu et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2512.22733 | FoldAct | FoldAct: Efficient and Stable Context Folding for Long-Horizon Search Agents | Shao et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2512.24601 | Recursive Language Models | Recursive Language Models | Zhang et al. | 2025 | arXiv preprint | A | agent |
| arXiv:2601.01885 | Agentic Memory | Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents | Yu et al. | 2026 | ACL 2026 (ACL Anthology; arXiv comment) | F | agent |
| arXiv:2601.03192 | MemRL | MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory | Zhang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2601.06007 | Don't Break the Cache | Don't Break the Cache: An Evaluation of Prompt Caching for Long-Horizon Agentic Tasks | Lumer et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2601.06377 | HiMem | HiMem: Hierarchical Long-Term Memory for LLM Long-Horizon Agents | Zhang et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2601.07190 | Focus (Active Context Compression) | Active Context Compression: Autonomous Memory Management in LLM Agents | Verma et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2601.10758 | External threats as user context | When External Threats Become User Context: Tricking Agents into Accepting Malicious Information | Chen et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2601.12030 | ARC | ARC: Active and Reflection-driven Context Management for Long-Horizon Information Seeking Agents | Yao et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2601.18285 | U-Fold | U-Fold: Dynamic Intent-Aware Context Folding for User-Centric Agents | Su et al. | 2026 | Findings of ACL 2026, DOI 10.18653/v1/2026.findings-acl.897 | A | agent |
| arXiv:2601.18642 | FadeMem | FadeMem: Biologically-Inspired Forgetting for Efficient Agent Memory | Wei et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2602.01053 | LRAgent | LRAgent: Efficient KV Cache Sharing for Multi-LoRA LLM Agents | Jeon et al. | 2026 | ICML 2026 (arXiv journal-ref) | A | agent |
| arXiv:2602.02474 | MemSkill | MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents | Zhang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2602.02579 | ProphetKV | ProphetKV: User-Query-Driven Selective Recomputation for Efficient KV Cache Reuse in Retrieval-Augmented Generation | Wang et al. | 2026 | arXiv preprint | A | contrast |
| arXiv:2602.07962 | LOCA-bench | LOCA-bench: Benchmarking Language Agents Under Controllable and Extreme Context Growth | Zeng et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2602.12108 | StateLM (Pensieve Paradigm) | The Pensieve Paradigm: Stateful Language Models Mastering Their Own Context | Liu et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2602.13692 | ThunderAgent | ThunderAgent: A Simple, Fast and Program-Aware Agentic Inference System | Kang et al. | 2026 | ICML 2026 (PMLR v306 proceedings PDF) | A | agent |
| arXiv:2602.13967 | Neuromem | Neuromem: A Granular Decomposition of the Streaming Lifecycle in External Memory for LLMs | Zhang et al. | 2026 | ICML 2026 (PMLR v306 proceedings PDF) | A | agent (dialogue-evaluated) |
| arXiv:2602.14038 | FluxMem | Choosing How to Remember: Adaptive Memory Structures for LLM Agents | Lu et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2602.21548 | DualPath | DualPath: Breaking the Storage Bandwidth Bottleneck in Agentic LLM Inference | Wu et al. | 2026 | ACM SIGCOMM 2026, DOI 10.1145/3789240.3829159 | A | agent |
| arXiv:2602.23592 | KEEP | KEEP: A KV-Cache-Centric Memory Management System for Efficient Embodied Planning | Yang et al. | 2026 | DAC 2026 (arXiv comment) | F | agent |
| arXiv:2603.04428 | Persistent Q4 KV (edge) | Agent Memory Below the Prompt: Persistent Q4 KV Cache for Multi-Agent LLM Inference on Edge Devices | Shkolnikov et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2603.04443 | AMV-L | AMV-L: Lifecycle-Managed Agent Memory for Tail-Latency Control in Long-Running LLM Systems | Bamidele et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2603.23516 | MSA | MSA: Memory Sparse Attention for Efficient End-to-End Memory Model Scaling to 100M Tokens | Chen et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2603.27490 | AgentSwing | AgentSwing: Adaptive Parallel Context Management Routing for Long-Horizon Web Agents | Feng et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2604.00131 | Oblivion | Oblivion: Self-Adaptive Agentic Memory Control through Decay-Driven Activation | Rana et al. | 2026 | EMNLP 2026 main (arXiv comment) | A | agent |
| arXiv:2604.01664 | ContextBudget / BACM-RL | ContextBudget: Budget-Aware Context Management for Long-Horizon Search Agents | Wu et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2604.02280 | Budgeted forgetting | Novel Memory Forgetting Techniques for Autonomous AI Agents: Balancing Relevance and Efficiency | Fofadiya et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2604.03143 | TokenDance | TokenDance: Scaling Multi-Agent LLM Serving via Collective KV Cache Sharing | Bian et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2604.04979 | Squeez | Squeez: Task-Conditioned Tool-Output Pruning for Coding Agents | Kovács et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2604.24971 | PolyKV | PolyKV: A Shared Asymmetrically-Compressed KV Cache Pool for Multi-Agent LLM Inference | Patel et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2605.06472 | PBKV | Efficient Serving for Dynamic Agent Workflows with Prediction-based KV-Cache Management | Zheng et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2605.12493 | LongMemEval-V2 | LongMemEval-V2: Evaluating Long-Term Agent Memory Toward Experienced Colleagues | Wu et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2605.19932 | PEEK | PEEK: Context Map as an Orientation Cache for Long-Context LLM Agents | Gu et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2605.22786 | LCGuard | LCGuard: Latent Communication Guard for Safe KV Sharing in Multi-Agent Systems | Asif et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2605.30785 | AdaCoM | Learning Agent-Compatible Context Management for Long-Horizon Tasks | Yi et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2605.30842 | CoMem | CoMem: Context Management with A Decoupled Long-Context Model | Zhang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2606.00408 | Masking regime map | Masking Stale Observations Helps Search Agents -- Until It Doesn't: A Regime Map and Its Mechanism | Zhang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2606.00866 | MORI | Idleness is Relative: Exploiting Tool-Call Idle Windows for Offloading in Agentic Systems with MORI | Xia et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2606.01065 | Leyline | Leyline: KV Cache Directives for Agentic Inference | Ma et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2606.11213 | CWL (Beyond Compaction) | Beyond Compaction: Structured Context Eviction for Long-Horizon Agents | Semenov et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2606.17016 | TokenPilot | TokenPilot: Cache-Efficient Context Management for LLM Agents | Xu et al. | 2026 | Findings of EMNLP 2026 (arXiv comment) | A | agent |
| arXiv:2606.19172 | User as Engram | User as Engram: Internalizing Per-User Memory as Local Parametric Edits | Li et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2606.20954 | LRE | Learning What Not to Forget: Long-Horizon Agent Memory from a Few Kilobytes of Learning | Lia et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2606.22953 | Plans Fade Fast | Plans Fade Fast: Why Context Management Is Load-Bearing for LLM Agents | Mehta et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2606.24775 | Agent-native memory study | Are We Ready For An Agent-Native Memory System? | Zhou et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2606.25161 | TrustMem | TRUSTMEM: Learning Trustworthy Memory Consolidation for LLM Agents with Long-Term Memory | Yang et al. | 2026 | Findings of EMNLP 2026, DOI 10.18653/2026.findings-emnlp.2419 | A | agent (dialogue-evaluated) |
| arXiv:2606.29178 | TraceRetain | Selective Memory Retention for Long-Horizon LLM Agents | Reddy et al. | 2026 | ICML 2026 (arXiv comment) | A | agent |
| arXiv:2606.30560 | TraceLab | TraceLab: Characterizing Coding Agent Workloads for LLM Serving | Zhu et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2607.00151 | SmoothAgent | SmoothAgent: Efficient Long-Horizon LLM-Based Agent Serving with Lookahead Context Engineering | Pan et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2607.00692 | Self-GC | Self-GC: Self-Governing Context for Long-Horizon LLM Agents | Hao et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2607.08032 | What to Keep, What to Forget | What to Keep, What to Forget: A Rate--Distortion View of Memory Compaction in LLMs and Agents | Colaco et al. | 2026 | arXiv preprint | A | non-original |
| arXiv:2607.10582 | MemDecay | MemDecay: Region-Aware KV Cache Eviction for Efficient LLM Agent Inference | Matam et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2607.19214 | Keepalive economics | Keeping the Cache Warm Pays: Keepalive Economics for Agentic Workloads | Khailo et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2607.20495 | Workload-aware MAS caching | Workload-Aware Caching for Multi-Agent Systems | Mohamed et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2607.21604 | AgentKVShift | AgentKVShift: Efficient KV Cache Reuse for Agentic Memory Systems | Pandey et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2607.23809 | ACM | ACM: Agentic Context Management for Long Horizon Tasks | Li et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2607.25915 | Penelope (latent reasoning; unrelated) | Penelope: Localized Latent Recurrence for Efficient Structured Reasoning | Chen et al. | 2026 | arXiv preprint | A | disambiguation only |
| arXiv:2607.26760 | Metis | Metis: Memory Foundation Model | Zhang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2607.27539 | Auditable deletion | Can an AI Assistant Really Forget? Auditable Deletion from Addressable Memory | Ramesh et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2607.27773 | ChronoMem | ChronoMem: Version Control and Semantic Rollback for Large Language Model Agent Memory | Su et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2608.02515 | LiveMem | LiveMem: Maintaining Memory State Continuity in Long-Running LLM Inference | Liu et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2608.14624 | CacheScout | Learning Agent Execution for KV-Cache Management in Agentic Serving | Zhang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2608.15127 | AgentSysBench | From LLM Inference to Agentic Workloads: Characterization and Implications for Serving Systems | Chang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2608.15939 | Rollback consistency (Aborted but Not Forgotten) | Aborted but Not Forgotten: KV-Cache Retention Breaks Rollback Consistency in Language Agents | Zhang et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2608.20397 | Nexus | Nexus: Depth-Adaptive KV-Cache Splicing and Retrieval-Decoupled Tool Routing for Agentic LLMs on Unified Memory | Arslan et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2608.21690 | Scroll (Context as an Environment) | Context as an Environment: Programmatic Context Management for Long-Horizon Agents | Lin et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2608.25523 | TOPAS | TOPAS: Workflow-Aware Prefix-State Scheduling for Multi-Agent LLM Serving | Ni et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2609.08566 | BIO-MEMART | BIO-MEMART: Biometric-Aware KV Cache Memory for Multi-User LLM Agents | Qian et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2609.23466 | RPMem | RPMem: Learning Long-Term Recurrent Parametric Memory Across Sessions for LLM Agents | Zhao et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2609.26121 | DTOC | DTOC: Dynamic Tool Output Compression for Adaptive Context Management in AI Agents | Chaturvedi et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2609.32278 | RR-Evict | RR-Evict: Fine-Grained Prefix Cache Eviction beyond LRU for Agentic LLM Serving | Pan et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2609.32395 | SMem (Memory as a cache) | Memory as a cache: Exact context reuse and deletion by construction | Wang et al. | 2026 | arXiv preprint | A | contrast |
| arXiv:2609.32521 | MemAgent (memory-provider routing) | MemAgent: Learning to Manage Heterogeneous Memory Providers for LLM Agents | Wei et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2609.32961 | Beyond Token Savings | Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents | Satish et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2609.33013 | Consolidation epistemics | The Epistemics of Agent Memory: Measuring, and Governing, the Consolidation Decision in Long-Horizon LLM Agents | Annapureddy et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2609.34060 | KVCMAS | KVCMAS: Efficient KV cache Correction for Shared Context in Multi-Agent Systems | Jeon et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2609.34649 | ContextEvo | Beyond Skill Evolution: Self-Evolving Context Management Policies for Long-Horizon Agent Harnesses | Li et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2609.37725 | Context Language Models (CLM) | Context Language Models | Shao et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2609.39819 | KVTether | Capture the lifecycle: KV Cache management in ReAct Agents with KVTether | Fu et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2610.06597 | HEAR | Can Agent Harnesses and Inference Engines Hear Each Other? The HEAR Protocol for Agentic LLM Serving | Zhao et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2610.07309 | Retrieval admissibility | The Right Memory in the Wrong Context: Verifying Retrieval Admissibility in Long-Term Agent Memory | Wang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2610.07782 | Persistent memory in MAS inference | Persistent Memory in Multi-Agent LLM Inference: What It Costs, What It Buys, and When You Can Tell | Son et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2610.07863 | ReFold | ReFold: Training-Free Reversible Inter-Turn Context Folding for Long-Horizon Agents | Su et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2610.10590 | Agent-controlled forgetting | Agent-Controlled Forgetting for Tool-Using Agents: Reversible Context Curation in Practice | Franke et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2610.11776 | DPPM | DPPM: Dual-Path Parametric Memory for Personalized Language Models | Chen et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2610.18014 | LatentRemedy | LatentRemedy: Efficient Remedy For Non-Prefix KV Cache Reuse in Multi-Agent Systems | Chen et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2610.18052 | Bemula | Can Agents Forget When Asked? A Benchmark for Memory Unlearning in LLM Agents | Xie et al. | 2026 | arXiv preprint | A | agent (dialogue-evaluated) |
| arXiv:2610.20633 | Context injection reliability | Context Injection and Long-Horizon Reliability: Separating Duplicate Recognition, Local Processing, and Counter Tracking | Serval et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2610.26825 | MemT-1.0 | MemT-1.0: Towards Memory-Native Evolution | Li et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2610.26836 | Same Simulation, Different Evidence | Same Simulation, Different Evidence: Where Retrieved Tool Output Costs LLM Agents Accuracy | Zhang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2610.28577 | Cache Engineering (AKV) | Cache Engineering for Agents | Fu et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2610.34817 | CACHELINT | Silent and Costly: Characterizing and Detecting Prompt-Caching Mis-Integration in LLM Agents | Zhang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2610.41291 | ASTC | In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents | He et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2610.41508 | HiState | HiState: Hierarchical Prefix Cache Management for Hybrid LLM Serving in Agentic Workloads | Pan et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2611.00391 | Penelope | Rethinking KV Cache Eviction for Agentic LLM Serving | Fan et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2611.01404 | Robot-fleet KV thrashing | Serving Agentic Robot Fleets: Workload Characterization, KV-Cache Thrashing, and Admission Control | He et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2611.06500 | Coca-Cola (latent tool compression) | Tools Need Not Speak in Text: Latent Context Compression for Agents | Liu et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2611.06956 | Octopus | Octopus: One Brain, Many Branches for Latent-KV Multi-Agent Reinforcement Learning | Sha et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2611.08638 | MORTIS | MORTIS: Compiler-Guided KV-Cache Management for LLM Agent Programs | Ma et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2611.08902 | Prefix-cache collapse renewal law | Inside the Trap: A Renewal Law for Prefix-Cache Collapse in LLM Agent Serving | Valse et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2611.09715 | Intent-Aware Caching | Intent-Aware Caching for Efficient LLM Serving | Arif et al. | 2026 | arXiv preprint | A | contrast |
| arXiv:2611.09721 | MemoryDojo | MemoryDojo: Benchmarking Poisoning Through LLM Agent Memory | Yang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2611.10240 | PACE (Planner-Aware Context Engine) | PACE: Keeping the Right Tokens in the KV Cache Is Not Enough for Long-Horizon LLM Agents | Chatterjee et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2611.12304 | Evolving Infra | Evolving Infra: Agent-Adaptive LLM Serving at Scale | Kang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2611.13412 | Bursts That Outlast Themselves | Bursts That Outlast Themselves: Persistent Degradation in Prefix-Cached Agent Serving | Huang et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2611.16487 | HeMeR | HeMeR: Heterogeneous Memory Reconciliation for Embodied Agents via Structured KV Reuse | Chun et al. | 2026 | NeurIPS 2026 Oral (arXiv comment) | F | agent |
| arXiv:2611.16627 | Folio | Folio: Recoverable Multi-Resolution Context Folding for Long-Horizon Language Agents | Ruan et al. | 2026 | arXiv preprint | A | agent |
| arXiv:2611.26980 | Contexture | Contexture: Runtime Context Eviction for High-Throughput Agent Serving | Hong et al. | 2026 | arXiv preprint | F | agent |
| arXiv:2611.34147 | Model-driven context management | Letting Models Manage Their Own Context: Where We Stand | Devoto et al. | 2026 | arXiv preprint | F | agent |

Venue-only papers (no arXiv record located; abstract read via OpenAlex): **LaMAR: Latent Multi-agent Collaboration via KV-Cache Communication for Automated Program Repair**, Jiao et al., ASE 2026, DOI 10.1145/3832783.3837423, depth A, role agent. **PACE: Predictive Adaptive Context Extraction for Long-Horizon LLM Agents**, Wei et al., ACL 2026 (Long Papers), DOI 10.18653/v1/2026.acl-long.1252. Depth: A (abstract via OpenAlex). Role: agent. Distinct from arXiv:2611.10240 (PACE, Planner-Aware Context Engine).

