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
