# Agent Context, Agent Memory and Agent-Specific KV-Cache Reuse (2023–2026): A Survey Toward a Jointly Governed Framework

*Literature cut-off: searches run on 2026-11-28. Every paper cited here was located on arXiv or at a venue and its abstract (at least) was fetched and read. Reading depth is given for every cited paper in §9.*

---

## 0. Scope, method and how to read this survey

### 0.1 What counts as an "Agent" workload here

The survey covers LLM agents that run **multi-turn autonomous loops**: chained tool calls, long-horizon reasoning, iterative task execution, cross-session continuation and dynamic memory updates. Ordinary chat, single-pass generation and retrieval-augmented generation (RAG) are **out of scope**. They appear only as *contrast*, marked `[contrast]`, when an agent method builds on them or departs from them (e.g., multi-turn chat KV retention, RAG non-prefix KV reuse). Surveys, position papers and conceptual frameworks are marked `[non-original]`. They are used only for framing, never as the sole support for a technical claim.

### 0.2 Search and verification protocol

| Item | Detail |
|---|---|
| Runs | Four ARIS `/research-lit` runs: Module 1 (context), Module 2 (memory), Module 3 (KV cache), cross-cutting coupling. |
| Sources that answered | arXiv API (≈100 queries in total), OpenAlex (14 queries), web search (8 queries), local PDFs. **Semantic Scholar returned HTTP 429 on every attempt, so it contributed nothing**. Venue-only papers that are not on arXiv and that OpenAlex did not surface may be missing. |
| Candidate sets | 45 (context) + 53 (memory, incl. 7 seeded from sibling tracks) + 50 (KV cache) + 24 (cross-cutting) + 4 recovered venue papers. Every candidate passed `verify_papers.py` (arXiv identity check), and titles were re-checked at wiki ingest. |
| Extraction | Abstract-level extraction by read-only fan-out workers, 100% coverage. Full text (PDF) read in part for the 24 papers marked **[F]** in §9. |
| Numbers | Every number in this survey is taken from the cited paper's abstract or PDF text. "Up to", averages and baselines are kept as the paper states them. Where a paper's abstract and body disagree, both are reported. |
| Venues | Stated only when an arXiv comment, a proceedings DOI or the venue's own page gives it. Otherwise "arXiv preprint". |
| Knowledge base | `research-wiki/` (109 paper pages; the 22 core pages are enriched from full text). Notes per module: `notes/m1_context.md`, `notes/m2_memory.md`, `notes/m3_kv.md`, `notes/x_cross.md`. |

**Scope of absence claims.** When this survey says "no located work does X", it means none of the ≈170 verified candidates (and nothing else the searches returned) does X as of 2026-11-28. Closed production systems are not covered.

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
| M2 memory types: transient context, short-term working, long-term structured, episodic, skill | §2.2 | strong for all five |
| M2 innovations: lifecycle governance; semantic filtering; task-bound reuse; cross-session transfer; dynamic eviction | §2.4 | strong / moderate / strong / moderate / strong |
| M2 disconnect from inference engine and KV cache | §2.6, §4 | strong |
| M3 techniques: prefix reuse; semantic cache reuse; lifecycle-aware; trajectory-specific; quantized; distributed | §3.2 | strong / **thin** (plan- and response-level only) / strong / strong / moderate / moderate |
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

| # | Class | Mechanism | Representative work (arXiv) | Depth |
|---|---|---|---|---|
| C1 | Masking / truncation / sliding window | Drop or placeholder old observations; keep a recent window | Complexity Trap 2508.21433; DeepMiner dynamic window 2510.08276; masking regime map 2606.00408 | F / A / A |
| C2 | LLM summarization / compaction | Periodically rewrite history into a summary | ReSum 2509.13313; ACON 2510.00615; SUPO 2510.06727; PAACE 2512.16970; CoMem (asynchronous) 2605.30842 | A / F / A / A / A |
| C3 | Learned compression or constant state | RL/SFT teaches *what* to keep | MEM1 2506.15841; ContextBudget/BACM-RL 2604.01664; AdaCoM 2605.30785 | A |
| C4 | Folding / branching | Sub-trajectories collapse to a return summary | Context-Folding 2510.11967; AgentFold 2510.24699; FoldAct 2512.22733; AgentSwing 2603.27490 | F / A / A / A |
| C5 | Agent-controlled context tools | Context maintenance as an explicit tool or API | CAT 2512.22087; ACM 2607.23809; Focus 2601.07190; ARC 2601.12030; model-driven compaction 2611.34147; StateLM 2602.12108 | A (2611.34147: F) |
| C6 | Object/lifecycle-based, recoverable eviction | Typed items, dependency or supersession analysis, recoverable archives | CWL 2606.11213; Self-GC 2607.00692; Scroll 2608.21690; Folio 2611.16627; DTOC 2609.26121; agent-controlled forgetting 2610.10590; Contexture 2611.26980 | A (Contexture: F) |
| C7 | Tool-output pruning / externalization | Keep only the needed evidence of a tool result; pointers to the rest | Squeez 2604.04979; context-window-overflow pointers 2511.22729; Coca-Cola latent tool compression 2611.06500 | A |
| C8 | Latent / soft-token compression | Replace text history with latent tokens | ASTC 2610.41291; Coca-Cola 2611.06500 | A |
| C9 | Cache-aligned context management | Keep the cacheable prefix stable; batch or pre-compute edits | Don't Break the Cache 2601.06007; ReFold 2610.07863; TokenPilot 2606.17016; SmoothAgent 2607.00151; CACHELINT 2610.34817 | F / A / A / A / A |
| C10 | Evolving playbooks / orientation maps | Persistent curated context across runs | ACE 2510.04618; PEEK 2605.19932; ContextEvo 2609.34649 | A |

### 1.3 Representative work in detail (full text read)

**MemGPT (arXiv:2310.08560).** *Principle*: OS-style virtual context. The bounded main context holds system instructions, a working context and a FIFO queue. Unbounded recall storage and archival storage sit outside, and the LLM pages data in and out with function calls. *Adaptation to agents*: the queue manager warns of memory pressure before evicting, so the model can save what matters first. Function chaining supports multi-step retrieval. *Limits*: all movement is in text; every page-in or page-out changes the prompt, and the design has no notion of the inference engine's cache.

**The Complexity Trap (arXiv:2508.21433; NeurIPS 2025).** *Finding*: in SWE-agent on SWE-bench Verified, across five model configurations, observation masking halves cost relative to the raw agent while matching, and sometimes slightly exceeding, the solve rate of LLM summarization. A hybrid lowers cost by a further 7% vs masking and 11% vs summarization. *Mechanism-level insight*: summarization causes "trajectory elongation" (longer runs), and summary calls cost up to 7.2% of instance cost. Each summarization call processes a unique sequence of turns, so cache reuse is limited to the summarizer's system prompt, even though on some APIs cache hits are up to 10x cheaper than misses. This is the earliest located evidence that **context policy and cache economics are entangled**.

**ACON (arXiv:2510.00615).** *Principle*: optimize the compressor's natural-language guidelines rather than model weights. Failure analysis contrasts trajectories that succeed without compression with ones that fail with it, and an LLM rewrites the guidelines. The optimized compressor is then distilled into smaller models. It compresses both history and the latest observation. *Results*: peak tokens down 26–54% on AppWorld, OfficeBench and multi-objective QA with better task success than compression baselines, and up to 46% improvement for smaller LMs. *Limit*: every compression rewrites the prompt, so the cached prefix is lost after the compression point.

**Context-Folding / FoldGRPO (arXiv:2510.11967).** *Principle*: two actions, branch (open a sub-trajectory) and return (summarize and rejoin), after which the branch's steps are removed. *Cache adaptation*: on return the agent **rolls the KV cache back to the branch position**, whose prefix is unchanged, so folding costs no re-prefill. This is one of the few context methods designed around KV state. *Training*: FoldGRPO adds token-level process rewards, an Unfolded Token Penalty and an Out-of-Scope Penalty. *Results*: with a 32K active budget and at most 10 branches, pass@1 is 62.0% on BrowseComp-Plus and 58.0% on SWE-Bench Verified, beating baselines that use a 327K window. RL adds 20.0 and 8.8 points.

**Don't Break the Cache (arXiv:2601.06007).** *Finding*: across OpenAI, Anthropic and Google, over 500+ DeepResearch Bench agent sessions with 10,000-token system prompts, provider prompt caching cuts API cost by 41–80%. The abstract reports a 13–31% improvement in time to first token. The paper's own Table 2 is more varied: 6.1% (Gemini 2.5 Pro, system prompt only) to 22.9% (Claude Sonnet 4.5), and two regressions, −8.8% for GPT-4o with full-context caching and −2.9% for Gemini 2.5 Pro when excluding tool results. Naive full-context caching can *increase* latency, because dynamic tool calls and results trigger cache writes that are never reused. Caching only the system prompt, or excluding dynamic tool results via explicit cache breakers, is more consistent. The paper also notes that changing tool definitions, for example through MCP tool discovery, invalidates the cached prefix.

**Model-driven compaction (arXiv:2611.34147).** Giving the model a context API in an open-source agent harness lets it decide when and what to compact. GPT 6.1 goes from 21% to 56% at a 32K budget on OfficeQA Pro v2, and Kimi uses up to 41% fewer input tokens. Engines can reuse the KV of the unchanged part of an edited context, cutting prefill by up to 15% per request.

### 1.4 Technical advantages and disadvantages

| Class | Advantages | Disadvantages (with evidence) |
|---|---|---|
| C1 masking/window | No model calls; keeps the prefix cacheable up to the masked span; strong baseline (2508.21433) | Benefit is regime-dependent, an asymmetric inverted-U against model capability (2606.00408); evicting a plan exchange that still shapes hidden states cuts ALFWorld success from 56.7% to 22.0% (2606.22953) |
| C2 summarization | Unbounded horizon; human-readable state | Extra model calls and trajectory elongation (2508.21433); irreversible loss; each compaction rewrites the prefix and discards KV (2610.28577, 2610.07863) |
| C3 learned compression | Learns task-specific retention; constant memory (MEM1: 3.5x performance at 3.7x less memory vs a 14B baseline) | Needs training per model/task; policy tied to one agent (AdaCoM reports a fidelity–reliability trade-off across agents, 2605.30785) |
| C4 folding | Large active-context cuts (10x in 2510.11967); natural fit to sub-tasks | Needs RL; FoldAct reports gradient dilution and self-conditioning collapse when summaries are treated as ordinary actions (2512.22733) |
| C5 agent-controlled | Adapts timing to the task (ARC: up to +11% on BrowseComp-ZH) | Models differ widely in when and how aggressively they compact (2611.34147); the extra tool calls add turns |
| C6 lifecycle/recoverable | Recoverability (DTOC, Scroll, Folio); dependency-aware (CWL: 89 sequential tasks over 80M tokens with no measured accuracy loss) | Mostly text-level; except for Self-GC's cache-aware commit and Contexture, they do not coordinate with the engine's KV |
| C7 tool-output pruning | Targets the largest token source (Squeez removes 92% of input tokens at 0.86 recall) | Evidence substitution: reading tool output through an index cost GPT-5.1/5.2 11.3/7.9 accuracy points (2610.26836) |
| C8 latent compression | High ratios (Coca-Cola: 70.01–89.24% fewer tokens) | Model-specific; not inspectable; ASTC depends on hybrid Gated-DeltaNet models |
| C9 cache-aligned | Directly attacks re-prefill (SmoothAgent: TTFT up to 11.9x lower; ReFold: KV memory per session halved) | Each covers one edit type; no shared contract with memory (§4) |

### 1.5 Core bottlenecks (the brief's five pain points)

1. **High inference cost for long sequences.** Token count is a poor proxy for cost. Across ≈35,000 runs on SWE-bench Verified and Terminal-Bench, policies using about a third as many tokens took 20–80% longer than the uncompressed agent (Beyond Token Savings, arXiv:2609.32961). Prompt caching changes cost by 41–80% (2601.06007). Cost therefore depends on cache reuse, not tokens alone.
2. **Invalid recomputation caused by context iteration.** Any edit to the prefix discards the KV after the edit point. Trim-based context engineering cost 1.85x the full-context baseline in Cache Engineering's measurement, and summary-based engineering cut cost by only about 7% while losing 5 accuracy points (arXiv:2610.28577, GPT-OSS-120B on 100 BrowseComp-Plus tasks). Summarizer calls themselves get little cache reuse (2508.21433). Context transformations invalidate KV and force re-prefill (SmoothAgent 2607.00151; TokenPilot 2606.17016).
3. **Context contamination from tool-returned information — thin evidence.** Located agent-specific evidence: superseded tool outputs make up 64% of recorded final-history tokens in Contexture's traces (2611.26980). Only a small fraction of a tool observation matters for the next step (Squeez, 2604.04979). Retrieving tool output instead of keeping it in context causes "evidence substitution" (2610.26836). An inserted irrelevant block makes a 400-step ledger task fail its counter in 20 of 20 seeds (2610.20633). No located paper measures *semantic* contamination (wrong or adversarial tool content) separately from volume. The related security work on externally supplied artifacts (arXiv:2601.10758) concerns content in the user request, not tool returns, so it is not used as evidence here.
4. **Fragmentation across multi-turn interactions.** In chat `[contrast]`, multi-turn performance drops 39% on average versus single-turn, and models that take a wrong turn do not recover (arXiv:2505.06120; ICLR 2026). In agents, plan information stops being visible yet still shapes later hidden states. Naive eviction breaks this dependency (2606.22953), and summarization loses details irreversibly (AgentFold 2510.24699; ACM 2607.23809 likewise notes that compression incurs information loss and is triggered by rigid heuristic rules).
5. **Long-task interruption caused by window limits.** LOCA-bench (2602.07962) shows performance degrades as environment state grows ("context rot"). Methods extend the horizon: about 100 turns in 32K with a dynamic window (2510.08276), 4,897 interaction steps with PACE (ACL 2026, DOI 10.18653/v1/2026.acl-long.1252), and 89 tasks over 80M tokens with CWL (2606.11213). But each extension is text-level, and as tokens accumulate the KV cache, not the text, becomes the binding resource (§3).

---

## 2. Module 2 — Agent memory management paradigms

### 2.1 Development trajectory

**2023: memory as text the agent writes for itself.** Generative Agents (arXiv:2304.03442) keep a natural-language memory stream, synthesize it into reflections and retrieve from it to plan. Reflexion (arXiv:2303.11366) stores verbal self-reflections in an episodic buffer that conditions later trials (91% pass@1 on HumanEval). Voyager (arXiv:2305.16291) grows a library of executable skills. ExpeL (arXiv:2308.10144) distils insights from experience. MemoryBank (arXiv:2305.10250) adds Ebbinghaus-curve forgetting. MemGPT (arXiv:2310.08560) gives memory an OS-like hierarchy. CoALA (arXiv:2309.02427, `[non-original]`) supplies the vocabulary of working, episodic, semantic and procedural memory.

**2024: workflows and benchmarks.** Agent Workflow Memory (arXiv:2409.07429) induces reusable workflows, with 24.6% and 51.1% relative success gains on Mind2Web and WebArena. LoCoMo (arXiv:2402.17753) and LongMemEval (arXiv:2410.10813) make long-term memory measurable. Both are conversational, so `[contrast]` for agent tasks.

**2025: memory systems and learned memory operations.** Structured stores appear: A-MEM's linked notes with memory evolution (arXiv:2502.12110), Zep's temporal knowledge graph (arXiv:2501.13956), Mem0's ADD/UPDATE/DELETE/NOOP pipeline (arXiv:2504.19413), and G-Memory's three-tier graph for multi-agent systems (arXiv:2506.07398). Multi-type designs follow: MIRIX's six memory types (arXiv:2507.07957), MemoryOS's short/mid/long tiers (arXiv:2506.06326) and MemOS (arXiv:2507.03724, arXiv:2505.22101), which adds KV-cache "activation memory". Memory operations become learnable: Memory-R1 (arXiv:2508.19828) with RL over ADD/UPDATE/DELETE/NOOP, Mem-α (arXiv:2509.25911) and MemAgent (arXiv:2507.02259). Experience and skill memory grow through ReasoningBank (arXiv:2509.25140) and Memp (arXiv:2508.06433). LightMem (arXiv:2510.18866) moves consolidation offline.

**2026: unified control, lifecycle, forgetting and memory-native models.** AgeMem (arXiv:2601.01885; ACL 2026) puts long-term and short-term memory into one RL-trained policy. Forgetting and eviction become research objects: FadeMem 2601.18642, Oblivion 2604.00131, budgeted forgetting 2604.02280, TraceRetain 2606.29178, LRE 2606.20954. So do lifecycle and governance: AMV-L 2603.04443, consolidation epistemics 2609.33013, ChronoMem versioning 2607.27773, retrieval admissibility 2610.07309, the Bemula forgetting benchmark 2610.18052 and auditable deletion 2607.27539. Parametric and latent memory move into the model: RPMem 2609.23466, User as Engram 2606.19172, Metis 2607.26760, MemT-1.0 2610.26825, LiveMem 2608.02515. Systems studies treat memory as a data-management problem: "Are We Ready For An Agent-Native Memory System?" 2606.24775 and Neuromem 2602.13967.

### 2.2 Classification by memory type (the brief's hierarchy)

| Type | Storage form | Retrieval | Update | Forgetting | Distillation | Representative (arXiv) |
|---|---|---|---|---|---|---|
| **Transient context memory** (what is in the prompt / KV now) | prompt tokens and their KV | positional (attention) | append, edit (Module 1) | masking, eviction, KV drop | summarization, folding | MemGPT main context 2310.08560; LiveMem bounded KV window 2608.02515; MemOS activation memory 2507.03724; Module 1 methods |
| **Short-term working memory** | compact state or summaries within a task | always in context | rewritten each turn or step | overwritten | merged into the state | MEM1 2506.15841; AgeMem STM tools (RETRIEVE/SUMMARY/FILTER) 2601.01885; CAT short-term interactions 2512.22087; MemoryOS short-term tier 2506.06326; MIRIX core memory 2507.07957 |
| **Long-term structured memory** | vector store, knowledge graph, linked notes, tiers; or parameters/latent state | embedding, graph traversal, index routing | LLM-decided ADD/UPDATE/DELETE; link evolution; temporal invalidation | decay, utility scores, explicit deletion | consolidation into higher-level notes or weights | Mem0/Mem0g 2504.19413; Zep 2501.13956; A-MEM 2502.12110; H-MEM 2507.22925; MemOS 2507.03724; RPMem 2609.23466; MemT-1.0 2610.26825 |
| **Episodic memory** | time-stamped events, reflections, trajectories | recency + relevance + importance | append and reflect | decay; reconsolidation | reflection → semantic insight | Generative Agents 2304.03442; Reflexion 2303.11366; ExpeL 2308.10144; HiMem 2601.06377; position paper 2502.06975 `[non-original]` |
| **Skill / procedural memory** | code, workflows, step instructions, plan templates | task matching | refine or contrast successes and failures | deprecate | trajectories → procedures | Voyager 2305.16291; AWM 2409.07429; Memp 2508.06433; hierarchical procedural memory 2512.18950 (2,851 trajectories → 187 procedures); LEGOMem 2510.04851; Agentic Plan Caching 2506.14852 |

A second axis is **representation**: textual or graph stores outside the model; experience and skill libraries; **parametric** memory (RPMem maps a backbone-agnostic latent memory to LoRA; User as Engram writes per-user facts into hash slots of an Engram table); **latent/intrinsic** memory (Metis's memory attention; MemT-1.0's Gated DeltaNet-2 token-level updates; LiveMem's fixed-capacity state); and **KV-as-memory** (MemOS activation memory; persistent per-agent Q4 KV, arXiv:2603.04428; KV blocks gated by biometric identity, BIO-MEMART 2609.08566).

### 2.3 Representative work in detail (full text read)

**MemOS (arXiv:2507.03724).** *Principle*: memory as an OS-managed resource. Three types, plaintext, activation (KV cache plus hidden states) and parameter memory, are wrapped in **MemCubes** whose metadata carry provenance, versioning and governance attributes. *Scheduling*: MemScheduler picks the type per task. Stable, frequently accessed content becomes activation memory (KV) to cut prefill; reusable rules are distilled into parameters; session-specific facts stay in plaintext. Plaintext recalled across sessions can be promoted to KV, and under-used KV demoted and archived. MemLifecycle models states (Generated, Activated, Merged, Archived) with snapshot/rollback; MemGovernance handles access control and audit. *Evidence*: on LoCoMo with GPT-4o-mini, MemOS has the best overall LLM-judge score (75.80, vs Memobase 72.01 and Mem0 64.57), but Memobase has the higher overall F1 (50.18 vs 45.27). In a KV-injection study that assumes memory is already pre-processed and cached on GPU, Qwen2.5-72B gets a 91.4% TTFT reduction in a long-context, short-query setting. *Gap*: this is the most complete memory↔KV design located, but the KV path is evaluated only in HuggingFace Transformers on one GPU. Cross-type migration, rollback and KV staleness after a memory update are described, not measured. There is no shared serving engine with prefix sharing or eviction pressure, and no harness context editing.

**AgeMem (arXiv:2601.01885; ACL 2026).** *Principle*: one policy controls both memories through six tools: ADD/UPDATE/DELETE on long-term memory and RETRIEVE/SUMMARY/FILTER on the context. It is trained with three-stage progressive RL and step-wise GRPO, with penalties for redundant storage, excessive tool use and context growth. *Evidence*: on ALFWorld, SciWorld, PDDL, BabyAI and HotpotQA, averages of 41.96% (Qwen2.5-7B) and 54.31% (Qwen3-4B) beat LangMem, A-Mem, Mem0 and Mem0g by 4.82 and 8.57 points over the best baseline. *Gap*: the context/memory unification is at the text level. Efficiency is measured only as prompt tokens (3.1–5.1% fewer than a RAG-based variant), with no KV or serving-engine measurement.

**Mem0 (arXiv:2504.19413).** *Principle*: an extraction phase emits candidate facts from the new message pair, an asynchronously refreshed summary and the last messages. An update phase compares each fact with the top similar memories and lets the LLM choose ADD, UPDATE, DELETE or NOOP. Mem0g stores a labeled graph and marks obsolete relations invalid instead of deleting them. *Evidence*: on LOCOMO, a 26% relative LLM-as-a-Judge gain over OpenAI's memory, 91% lower p95 latency and >90% token-cost saving versus full context. Full context still keeps the highest judge score (≈72.9). *Gap*: conversational evaluation only, and LLM calls on every message pair.

**A-MEM (arXiv:2502.12110).** *Principle*: Zettelkasten-style notes (content, keywords, tags, description, embedding, links). New notes link to neighbours, and **memory evolution** rewrites the neighbours' descriptions. *Evidence*: about 1,200 tokens per memory operation. In the ablation (GPT-4o-mini, multi-hop F1), removing both linking and evolution drops the score from 27.02 to 9.65. *Gap*: in-place rewriting of stored notes means any cached encoding of those notes goes stale. A-MEM is exactly the kind of "agentic memory" whose re-encoding cost AgentKVShift targets (§3.3.3).

**Agent-native memory systems study (arXiv:2606.24775).** Decomposes agent memory into representation/storage, extraction, retrieval/routing and maintenance, and evaluates 12 systems and two baselines on 11 datasets. No single architecture dominates; effectiveness depends on how well the memory structure matches the workload bottleneck, and localized maintenance is cheaper than global reorganization. The study treats memory as a data-management system and does not consider the inference layer.

### 2.4 Agent-specific memory-management innovations (the brief's five)

| Innovation | What has been done (arXiv) | Evidence level |
|---|---|---|
| **Memory lifecycle governance** | MemOS lifecycle states, versioning and audit (2507.03724); AMV-L utility-scored lifecycle tiers, 3.1x throughput and 4.4x lower p99 latency vs TTL retention (2603.04443); governed consolidation with poison resistance, reversibility and audit (2609.33013); ChronoMem version control and semantic rollback (2607.27773); retrieval admissibility across principals and lifecycle states (2610.07309) | strong (system and governance designs); weak on measured end-to-end guarantees |
| **Semantic memory filtering** | AgeMem FILTER (2601.01885); Oblivion uncertainty-gated reads, up to 73% lower token cost at 120K-token spans (2604.00131); LightMem sensory filtering (2510.18866); MemAgent routing across heterogeneous providers, +10.0% average accuracy (2609.32521); FluxMem structure selection (2602.14038) | moderate |
| **Task-bound memory reuse** | AWM (2409.07429); Memp (2508.06433); ReasoningBank (2509.25140); LEGOMem (2510.04851); Dynamic Cheatsheet (2504.07952); Agentic Plan Caching, 50.31% lower cost and 27.28% lower latency on average (2506.14852) | strong |
| **Cross-session memory transfer** | RPMem compiles sessions into model-independent latent memory and maps it to backbone-specific LoRA, 85.52% on PERMA, transferable across backbones (2609.23466); Memp transfers procedural memory to weaker models (2508.06433); Zep temporal KG (2501.13956); LongMemEval-V2 tests environment experience for web agents (2605.12493) | moderate |
| **Dynamic memory eviction** | TraceRetain bounded store with utility features, robust to 75% distractor writes (2606.29178); FadeMem decay plus fusion, 45% storage reduction (2601.18642); LRE kilobyte-scale learned scorer, 93% of full-history accuracy (2606.20954); budgeted forgetting (2604.02280); MemoryBank Ebbinghaus forgetting (2305.10250) | strong |

### 2.5 Comparison of memory paradigms

| Paradigm | Applicable scenario | Advantages | Disadvantages / implementation limits |
|---|---|---|---|
| Flat textual/vector store (Mem0, MemoryBank) | personalization, multi-session assistants | simple; model-agnostic; cheap retrieval | LLM calls per write; retrieved text must be re-encoded every time (§2.6) |
| Structured graph / linked notes (Zep, A-MEM, G-Memory, H-MEM) | relational and temporal facts; multi-agent collaboration traces | multi-hop and temporal reasoning (Zep: 94.8% vs MemGPT 93.4% on DMR) | in-place updates rewrite stored text; graph maintenance cost (Mem0g search latency higher than Mem0) |
| OS-style hierarchical tiers (MemGPT, MemoryOS, MIRIX, MemOS) | long-running assistants | explicit promotion/demotion between tiers | tier policies are heuristic; only MemOS includes the KV tier, and it is not evaluated in a serving engine |
| Experience / skill memory (AWM, Memp, ReasoningBank, Voyager) | repeated task families, web and embodied agents | large task-level gains; transferable | needs reliable success signals; quality scores do not predict transfer (ρ = −0.24, 2609.33013) |
| Learned memory operations (Memory-R1, Mem-α, AgeMem, MemSkill) | long-horizon agents with sparse rewards | learns what to store and forget (Memory-R1 trains on 152 QA pairs) | training cost; fixed tool sets; text-level only |
| Parametric memory (RPMem, User as Engram) | per-user or per-agent persistence | constant update cost; no context tokens (User as Engram: ~33,000x smaller footprint than per-user LoRA) | deletion is hard (auditable deletion still leaves detectable traces, 2607.27539); training required |
| Latent / memory-native models (Metis, MemT-1.0, LiveMem, MSA) | very long streams; continuity after context turnover | memory state survives context eviction; MemT-1.0: 1.86x end-to-end speedup and 66x less persistent storage than full-context KV at 128K | new architectures and serving paths; prefix caching for recurrent states is still an open serving problem (HiState 2610.41508) |
| KV-as-memory (MemOS activation memory, persistent Q4 KV 2603.04428, BIO-MEMART 2609.08566) | hot, stable memory; edge multi-agent | skips prefill (Q4 KV reload: TTFT up to 136x faster than re-prefill) | model-specific; position and context dependence of KV (§3.5, §4.3) |

### 2.6 Core bottlenecks, including the disconnect from the inference engine and KV cache

1. **Every retrieval is re-encoded.** Agent memory systems return text, which the engine must prefill again on every retrieval. For structured agentic memories this "dominates prefill latency", and RAG-oriented selective-recompute methods degrade on such units (AgentKVShift, arXiv:2607.21604). MemOS shows the potential of KV-form memory (91.4% TTFT reduction in one setting) but outside a serving engine.
2. **Memory updates do not reach cached state.** Mem0's UPDATE/DELETE and A-MEM's memory evolution rewrite stored items in place. No located text-memory system tracks which cached KV encodes a now-stale item. HeMeR (arXiv:2611.16487; NeurIPS 2026 Oral per its arXiv comment) is the exception for embodied agents: it reconciles only the KV ranges affected by memory insert, evict or reorder. Its own limitation section leaves concurrent multi-agent updates to shared memory and KV consistency unaddressed.
3. **Forgetting is not honored end to end.** Across six mainstream memory systems and three backbones, no configuration passes more than 1.5% of forget requests end to end (Bemula, arXiv:2610.18052). Auditable deletion from addressable K/V rows passes recall and deletion checks on six of eight records at under 2% perplexity cost, yet a per-record attack can still tell edited memory from never-stored memory (arXiv:2607.27539). At the serving layer, KV retained across a logical rollback keeps influencing decisions (§4.3).
4. **Evaluation cannot see the cost or benefit.** A persistent reasoning-trace tier adds +0.368 MiB of peak KV with no detectable accuracy change (+0.015, 95% CI [−0.011, +0.046]). The authors argue the null is structural: single-question benchmarks give each item its own evidence (arXiv:2610.07782). Memory quality degrades as memory grows under streaming insertion (Neuromem, 2602.13967). No single memory architecture dominates (2606.24775).
5. **Write-path cost.** LLM calls on every write (Mem0; A-MEM ≈1,200 tokens per memory operation) are one reason LightMem moves consolidation offline ("sleep-time" updates, 2510.18866). None of these schedules memory maintenance against inference-engine load.
6. **Memory-native models need a new serving path.** Intrinsic memory states (LiveMem, MemT-1.0, Metis) avoid re-encoding but cannot use token-addressable prefix caches as they are. For hybrid models, prefix reuse needs recurrent-state checkpoints, and agents revisit prefixes whose checkpoints were never saved or were evicted, which forces dedicated checkpoint management (HiState, arXiv:2610.41508). Deleting from such states is unsolved.

---

## 3. Module 3 — KV-cache reuse in inference engines for Agent workloads

### 3.1 Development trajectory

**2023–2024: a general substrate, built for chat and RAG.** Prefix sharing via radix trees (SGLang/RadixAttention, arXiv:2312.07104), modular prompt caching (Prompt Cache, arXiv:2311.04934; MLSys 2024) and KV-centric disaggregation (Mooncake, arXiv:2407.00079) set the defaults. Two lines are `[contrast]`. Multi-turn chat retention: Pensieve (arXiv:2312.05516) and CachedAttention (arXiv:2403.19708). RAG non-prefix reuse: CacheBlend 2405.16444, EPIC 2410.15332, Block-Attention 2409.15355, KVLink 2502.16002. The first agent-aware serving work targets **tool interception**: InferCept (arXiv:2402.01869) finds that discarding and recomputing context at each external interaction wastes 37–40% of forwarding time. Conveyor (arXiv:2406.00059) overlaps tool execution with decoding, and Parrot (arXiv:2405.19888) exposes application data flow to the server.

**2025: program-level and multi-agent awareness.** Autellix (arXiv:2502.13965) schedules calls with program-level context. Multi-agent workflows get cache managers driven by workflow structure: KVFlow 2507.07400, TokenCake 2510.18586. Cross-agent and cross-model sharing appears: DroidSpeak 2411.02820, KVCOMM 2510.12872, multi-adapter reuse with Activated LoRA 2512.17910. Continuum (arXiv:2511.02230) retains KV across tool calls with a time-to-live. LMCache (arXiv:2510.09665) becomes a shared KV layer under vLLM and SGLang.

**2026: agent-native cache management.** The work divides into five lines.
- *Eviction redesigned for agents*: Penelope 2611.00391, RR-Evict 2609.32278, MemDecay 2607.10582, CacheScout 2608.14624, PBKV 2605.06472, PACE 2611.10240.
- *Harness semantics enter the engine*: KVTether 2609.39819, HEAR 2610.06597, Contexture 2611.26980, MORTIS 2611.08638, Evolving Infra 2611.12304.
- *Agents edit their cache directly*: Cache Engineering/AKV 2610.28577, Leyline 2606.01065.
- *Memory-unit KV reuse*: AgentKVShift 2607.21604, HeMeR 2611.16487.
- *Stability and characterization*: TraceLab 2606.30560, AgentSysBench 2608.15127, metastable prefix-cache collapse 2611.13412 and 2611.08902, robot-fleet KV thrashing 2611.01404.

### 3.2 Classification of mainstream methods (the brief's six techniques)

| # | Technique | Key idea | Representative work (arXiv) | Agent-specific? |
|---|---|---|---|---|
| K1 | **Prefix cache reuse**, agent-tuned | Keep reusable prefixes (system prompt, tool definitions, history) resident; agent-aware eviction and prefetch | SGLang 2312.07104 (substrate); Penelope 2611.00391; RR-Evict 2609.32278 (P99 TTFT up to −75.4% vs LRU); KVFlow 2507.07400 (up to 2.19x vs SGLang hierarchical cache); CacheScout 2608.14624 (hit rate +10–18 points); PBKV 2605.06472; MORTIS 2611.08638; HiState 2610.41508 | yes (substrate: partly) |
| K2 | **Cross-turn retention across tool pauses** | Do not evict KV while the agent waits on a tool; offload by idleness | InferCept 2402.01869; Continuum 2511.02230; MORI 2606.00866 (+64% throughput, −72% p90 TTFT); TokenCake 2510.18586 (latency up to −47.06%); client-side keepalive vs provider TTL 2607.19214 (post-pause cost up to 12.5x lower) | yes |
| K3 | **Lifecycle-aware cache management** | Use message/region/plan lifecycle from the harness | KVTether 2609.39819; MemDecay 2607.10582; PACE 2611.10240; HEAR 2610.06597; Contexture 2611.26980; TokenPilot 2606.17016; Self-GC cache-aware commit 2607.00692 | yes |
| K4 | **Agent trajectory-specific optimization** | Cache operations that follow trajectory edits: rollback, drop, splice, fork | Context-Folding KV rollback 2510.11967; Cache Engineering/AKV 2610.28577; Leyline 2606.01065; SmoothAgent 2607.00151 (TTFT up to 11.9x lower); Octopus fork/rewind/read_thread 2611.06956; ReFold 2610.07863 | yes |
| K5 | **Non-prefix and cross-agent reuse** | Reuse KV computed under a different prefix or agent, then correct it | AgentKVShift 2607.21604; KVCOMM 2510.12872 (>70% reuse, up to 7.8x speedup); KVCMAS 2609.34060; LatentRemedy 2610.18014; DroidSpeak 2411.02820; TokenDance 2604.03143; LRAgent 2602.01053; `[contrast]` CacheBlend 2405.16444, EPIC 2410.15332 | yes (contrast rows: no) |
| K6 | **Semantic cache reuse** — *thin* | Reuse at the level of plans or tool results, not KV | Agentic Plan Caching 2506.14852; tool-result caching (35.2% of redundant searches removed, AgentSysBench 2608.15127); workload-aware caching of intermediate results in multi-agent DAGs 2607.20495; `[contrast]` Intent-Aware Caching 2611.09715 | yes (response-level only) |
| K7 | **Quantized / compressed caching** | Store or share KV in low precision | PolyKV 2604.24971 (15 agents: 19.8 GB → 0.45 GB); persistent Q4 KV per agent 2603.04428; Q-KVComm 2512.17914 (5–6x compression between agents); AgentKVShift under 2- and 4-bit KV | partly |
| K8 | **Distributed / tiered caching** | Disaggregated storage, GPU–CPU–SSD tiers, cross-node transfer | DualPath 2602.21548 (SIGCOMM 2026; up to 1.87x offline and 1.96x average online throughput on production agentic workloads); Evolving Infra 2611.12304 (P95 TTFT up to 14x lower vs Dynamo); LMCache 2510.09665; HiState SSD checkpoints 2610.41508; Penelope GPU–CPU tier; `[contrast]` Mooncake 2407.00079 | partly to yes |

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
*Core principle.* Agentic memory systems (e.g., A-MEM) curate retrieved units with LLM-generated metadata, and every retrieval re-encodes these units, which dominates prefill. Training-free reuse methods built for RAG (CacheBlend, ProphetKV) choose which tokens to recompute and leave the rest stale; they degrade on structured memories. AgentKVShift observes that the per-memory reuse residual decomposes into a **shared memory-level offset plus small token-wise fluctuations**. It estimates the offset from a small probe set and corrects every reused token, including the ones it does not recompute.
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
| K1 prefix reuse | Exact; supported by mainstream engines; large hit rates when prefixes are stable (Octopus reports 89.6% KV hit rate with fork-based sharing) | Fragile under edits: context truncation can halve the prefix hit ratio (LMCache 2510.09665); burst-induced metastable collapse to ≈10% hit ratio (2611.13412) or zero hits (2611.08902) |
| K2 retention across pauses | Directly targets tool-call idle time; large JCT gains (Continuum) | Needs tool-duration estimates or idleness proxies (MORI); pinned KV competes with batching (TOPAS 2608.25523) |
| K3 lifecycle-aware | Uses semantics the engine cannot infer (KVTether, MemDecay: system-token half-lives 148–189 decoding steps vs 14–16 for scratchpad tokens) | Each system defines its own signals and interface; HEAR proposes a protocol, but no shared lifecycle model exists |
| K4 trajectory operations | Turns context edits into cache edits (AKV, Leyline: replay cache-hit +11.2 points, latency −241 ms) | History-dependent states complicate reuse and correctness; RoPE re-rotation and splice seams can drift (Nexus 2608.20397 measures this) |
| K5 non-prefix / cross-agent | Large reuse in multi-agent settings (KVCOMM >70%) | Approximate: naive reuse under conflicting tasks drops quality by up to 90% (LatentRemedy 2610.18014); corrections are model-specific |
| K6 semantic (response-level) | Skips whole LLM calls (Plan Caching: −50.31% cost) | Not KV reuse; correctness depends on matching and on external data staying the same |
| K7 quantized | Fits more agent contexts (Q4: 4x more than FP16) | Quality loss is model-dependent (Q4 perplexity −0.7% to +3.0%) |
| K8 distributed / tiered | Capacity beyond HBM; production-scale throughput gains (DualPath; Evolving Infra) | Transfer I/O becomes the bottleneck (DualPath's premise); tier decisions lack task semantics unless fed by the harness |

### 3.5 Core shortcomings (the brief's six)

1. **The hierarchical structure of agent memory is not represented.** Engines see token sequences split into a reusable prefix and an opaque suffix. MORTIS names this "intra-prompt heterogeneity" (2611.08638). Agent context regions differ by an order of magnitude in useful lifetime (MemDecay), and retrieved memory units are re-encoded on every retrieval (AgentKVShift). Only MemOS (outside a serving engine) and HeMeR (embodied agents) give memory tiers a KV representation.
2. **Cache redundancy and invalidation in multi-turn reasoning.** Zombie KV takes up to 36.3% of cache capacity (KVTether). Multi-agent All-Gather rounds duplicate KV, which TokenDance compresses 11–17x. Per-agent copies of a shared 4K context take 19.8 GB for 15 agents before sharing (PolyKV). Production harnesses re-prefill on every edit (Leyline 2606.01065).
3. **Cache misalignment caused by dynamic tool invocation.** Tool pauses trigger eviction of KV that will be reused (InferCept; Continuum; MORI). Recently produced KV often waits on tools, which makes 71–95% of LRU evictions wrong-direction (KVTether). Changing tool definitions invalidates the cached prefix (2601.06007). Splicing precompiled tool-schema KV into a live context needs RoPE seam repair, with gains of 1.1–1.7x TTFT at moderate depth and parity at deep context (Nexus).
4. **Low cache reuse in long-horizon tasks.** Realized hit ratios are 28.1–39.8% against an 82.8% maximum (KVTether). TraceLab reports "high but imperfect prefix cache hit rates" over ≈4,300 coding-agent sessions (2606.30560). Closed-loop agent sessions can lock into an all-miss regime after a burst (2611.08902). Long-horizon agents also fail with the needed tokens resident in cache, because their rotary distance to the query grows: PACE passes 97% of tests at 100K tokens versus 42% for H2O and 3% for SnapKV under the same 2,048-token budget (2611.10240).
5. **Invalid recomputation caused by context iteration.** Any summarization, trim or edit invalidates the suffix KV: trim costs 1.85x full context (AKV), and context transformations force blocking re-prefill (SmoothAgent). Tail-first eviction discards the most expensive tokens (Penelope: 2.93x next-request speedup at 128K when evicting from the head instead).
6. **Cache management is decoupled from agent memory.** No engine exposes an API through which a memory write, consolidation or deletion updates or invalidates the corresponding KV. AgentKVShift reuses memory KV per retrieval but does not manage residency or staleness. MemOS migrates memory into KV outside a serving engine. KV retained across a logical abort breaks rollback consistency (§4.3). Even KV used *as* memory (BIO-MEMART, persistent Q4 KV) has no lifecycle beyond store-and-reload.
