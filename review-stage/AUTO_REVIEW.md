# Auto Review Log — SURVEY.md

- Run: run_20261128_8c2a42a2, started 2026-11-28
- Reviewer: Cursor bridge (`mcp__cursor__cursor` → `mcp__cursor__cursor-reply` on one thread), requested model `gemini-4-hydrogen-xhigh` (bridge reports "Gemini 4 Hydrogen 300K Extra High"), cwd = project root. Substituted for the Codex reviewer per user instruction.
- Executor: Claude Opus 5.5 (Anthropic) → reviewer family Google; different families.
- Difficulty: medium. Max rounds: 4. Stop rule (user instruction, overrides the skill's gate): stop when the score stops improving or after 4 rounds. `review_gate.py` has no Cursor route, so it is not used.
- Bridge test before Round 1: OK (reported "OK 10" for SURVEY.md's top-level sections).
- Artifact under review: `SURVEY.md` (documents-only survey; no experiments). Evidence for reviewers: `research-wiki/papers/` (each page has the fetched arXiv abstract), `notes/`, `RESEARCH_BRIEF.md`, `LOG.md`.

## Round 1 (2026-11-28)

### Assessment (Summary)
- Score: 7/10
- Verdict: almost
- Key criticisms: AgentInfer mischaracterized (it pre-computes KV for compacted context); Plans Fade Fast results conflated; "unchanged part" should be "unchanged suffix"; missing works (CLM, KEEP, AgentDiet, RLM, DPPM, MemoryDojo, TrustMem, U-Fold, Cache-to-Cache, LCGuard; named baselines MemRL, ProphetKV, H2O, SnapKV); HeMeR also evaluated on HF Transformers; role tags and non-original rule (D6); Module 2 had six subsections; taxonomy axis overlaps; §4.4 claim too brittle; §7 tension between approximate reuse and strict deletion, orphan G11, B2/C4/E1 under-specified; venue labels; MemAgent name clash; page-count mismatch.

### Reviewer Raw Response

<details>
<summary>Click to expand full reviewer response</summary>

Score: 7/10
Verdict: almost

### Ranked Critical Weaknesses

1. **Factual misrepresentation of `AgentInfer` (`arXiv:2512.18337`) in §4.2 and §4.4 (cross-layer counterexample)**
   - *Issue*: §4.2 (line 301) claims for `AgentInfer` that `"Context compression and KV-aware scheduling are separate components; no described link from compression to KV state"`, and §4.4 (line 318) repeats `"AgentInfer bundles components without stating a cross-layer link"`. In the paper's PDF text (`.aris/tmp/txt/2512.18337.txt` §5.2 `AgentCompress`, Fig. 2 `Pre-calculate KV`, and §6.3), `AgentCompress` explicitly links context compression to KV state by asynchronously pre-computing the KV cache of the summarized/reconstructed context before swap-in (`"to avoid KV (re-)computation cost due to prefix changes of many originally cached tokens as well as the summarized content"`). Meanwhile, `research-wiki/papers/lin2025_towards_efficient_agents.md` remains an unpopulated `_TODO._` stub despite `2512.18337` being marked depth **F** in §9.
   - *MINIMUM fix*: Reword the `AgentInfer` row in §4.2 and sentence in §4.4 to note that `AgentCompress` *does* asynchronously pre-compute KV for compacted context (a C→K link), while its true cross-layer gap is that `AgentSAM` memory is used only for speculative-decoding token drafts (not KV residency/invalidation) and no unified object identity or deletion consistency links all three layers.

2. **Causal conflation on `Plans Fade Fast` (`arXiv:2606.22953`) in §1.4 and §1.5.4, plus imprecision on `2611.34147`**
   - *Issue*: §1.4 (line 106) states `"evicting a plan exchange that still shapes hidden states cuts ALFWorld success from 56.7% to 22.0% (2606.22953)"`, and §1.5.4 (line 120) echoes `"plan information stops being visible yet still shapes later hidden states. Naive eviction breaks this dependency (2606.22953)"`. The abstract in `research-wiki/papers/mehta2026_plans_fade_fast.md` explicitly separates its two experiments: replay pairing measures hidden-state sensitivity to retaining an exchange (warning it is `"not isolated plan content or later eviction"`), whereas `56.7% → 22.0%` is under naive eviction where **`"preserving or re-surfacing only the plan does not recover the gap"`** (`"context policies should preserve broader task state, not plans alone"`). Separately, for `arXiv:2611.34147` (§1.3 line 99 and §4.1 line 287; also an unpopulated `_TODO._` stub despite depth **F**), the survey writes `"unchanged part"` where the paper's abstract and Fig. 1 (`.aris/tmp/txt/2611.34147.txt`) specifically test reusing the `"unchanged suffix"` after mid-history edits.
   - *MINIMUM fix*: Reword §1.4 and §1.5.4 to separate the two results from `2606.22953` (hidden-state decay vs naive eviction + failure of plan-only retention) and change `"unchanged part"` to `"unchanged suffix"` in §1.3 and §4.1.

3. **Missing high-signal 2024–2026 agent works (including baselines already named in prose and papers present in workspace logs) + omitted `HeMeR` substrate caveat**
   - *Issue*:
     - **Unreferenced baselines named in text**: `MemRL` (`arXiv:2601.03192`, cited in §4.2), `Memobase` (cited in §2.3), `ProphetKV` (cited in §3.3.3), and `H2O` / `SnapKV` (cited in §3.5.4) are used as named comparisons without entries in §9 or `[contrast]` markers.
     - **Directly relevant missing agent context/memory/KV papers verified in local PDFs/logs**:
       - `Context Language Models` (`CLM + SCR`, `arXiv:2609.37725`, Shao et al., 2026) — cited in four downloaded core PDFs (`Octopus`, `Contexture`, `Cache Engineering`, `2611.34147`) as a learned in-place context-editing + **Suffix Cache Reuse** baseline.
       - `KEEP` (`arXiv:2602.23592`, Yang et al., 2026) — KV-cache-centric memory management for embodied planning, evaluated head-to-head inside `HeMeR` (`2611.16487`) and directly relevant to §4.2/§4.4.
       - `AgentDiet` (`Reducing Cost of LLM Agents with Trajectory Reduction`, Xiao et al., *FSE 2026*, `doi:10.1145/3797084`) — primary context-reduction baseline in `Contexture` (`2611.26980`).
       - `Recursive Language Models` (`arXiv:2512.24601`, Zhang et al.) — foundational programmatic/recursive context-environment work cited by `Octopus` and `PEEK`.
       - `DPPM` (`arXiv:2610.11776`, Dual-Path Parametric Memory) — summarized in sibling track `../native_memory/research-wiki/papers/chen2026_dppm_dualpath_parametric.md` and directly relevant to §2.2/§2.5 parametric memory.
       - `SeKV` (`arXiv:2606.31145`, hierarchical semantic memory + resolution-adaptive KV), `Cache-to-Cache` (`ICLR 2026`, Fu et al., cited in `Octopus` & `Cache Engineering`), `LaMAR` (*ASE 2026*, `doi:10.1145/3832783.3837423`), `AAFLOW+` (`arXiv:2607.10987`), `LCGuard` (`arXiv:2605.22786`), `MemoryDojo` (`arXiv:2611.09721`), `TrustMem` (*Findings of EMNLP 2026*, `doi:10.18653/2026.findings-emnlp.2419`), `U-Fold` (*Findings of ACL 2026*, `arXiv:2601.18285`), `MemServe` (`arXiv:2406.17565`), `Nexus` follow-up / `AsymCache` (cited in `Penelope`), and `A Survey on Long-Term Memory Security in LLM Agents` (*EMNLP 2026*, `doi:10.18653/2026.emnlp-main.2296`) — all present in `.aris/tmp/lit/*_openalex.txt` or local PDF bibliographies. Note especially `MemoryDojo` / `TrustMem` / the EMNLP 2026 memory-security survey directly bear on §1.5.3's `"thin evidence"` claim on semantic contamination/poisoning.
       - *Possible gaps* (not in local OpenAlex/PDF logs): `HippoRAG` / `HippoRAG 2` (structured graph associative memory contrast), `LangMem` (used as a baseline in `AgeMem` and `Mem0` PDFs), `Letta` (MemGPT successor evaluated in `2606.24775`), `Search-R1` (search-agent RL baseline).
     - **Omitted `HeMeR` substrate qualification (§4.2, §4.4)**: §4.4 discounts `MemOS` partly because it evaluates its KV path `"outside a serving engine"` (HF Transformers), while leaving `HeMeR` unqualified beyond `"embodied agents"` / multi-agent concurrency. Yet `HeMeR` Appendix B.2 Table 8 (`.aris/tmp/txt/2611.16487.txt`) shows it is likewise built on **PyTorch + HuggingFace Transformers + PEFT** (2× RTX A6000), not a shared multi-tenant serving engine with eviction/prefix-sharing pressure.
   - *MINIMUM fix*: Add `CLM` (`2609.37725`), `KEEP` (`2602.23592`), `AgentDiet` (`FSE 2026`), `SeKV` (`2606.31145`), `DPPM` (`2610.11776`), `MemoryDojo` (`2611.09721`), `Cache-to-Cache`, `LaMAR`, `LCGuard`, and the named baselines (`MemRL`, `Memobase`, `ProphetKV`) to the relevant sections and §9 (or state explicit exclusion criteria for non-KV/chat baselines); explicitly note `HeMeR`'s HuggingFace Transformers/PEFT evaluation substrate in §4.2 and §4.4.

4. **Scope consistency (`agent` vs `contrast`), `[non-original]` rule violation in `D6`, and missing inline tags**
   - *Issue*:
     - **§0.1 `[non-original]` violation**: §0.1 (line 12) states surveys/conceptual frameworks `"are used only for framing, never as the sole support for a technical claim"`. Yet §4.3 `D6` (line 314) reads: `"No benchmark holds one budget across KV, prompt and agent memory (stated by 2607.08032)."` Here `2607.08032` (a survey marked `non-original` in §9) both lacks its `[non-original]` tag and serves as the sole citation for that technical claim.
     - **Non-agent / general serving & architecture papers tagged `agent` in §9**: `LMCache` (`2510.09665`, evaluated on multi-round QA & document analysis; flagged `no (general)` in `notes/m3_kv.md`), `SMem` (`2609.32395`, FineWeb-Edu perplexity & synthetic needle retrieval; flagged `no (architecture)` in `notes/m3_kv.md`), and `SGLang` (`2312.07104`, general structured-LM programming across chat/RAG/JSON/agents; flagged `partly` in `notes/m3_kv.md`) are all tagged `agent` in §9, unlike `Mooncake` (`contrast`).
     - **Conversational-only memory systems tagged `agent` despite §2.1 marking their benchmarks `[contrast]`**: §2.1 marks `LoCoMo` and `LongMemEval` `[contrast]` (`"Both are conversational, so [contrast] for agent tasks"`), yet systems evaluated solely or primarily on conversational/personalization benchmarks with no autonomous tool loops — notably `MemoryBank` (`2305.10250`, SiliconFriend chatbot; flagged `contrast` in `notes/m2_memory.md`), `Mem0` (`2504.19413`, §2.3 admits `"conversational evaluation only"`), `MemoryOS` (`2506.06326`), `Memory-R1` (`2508.19828`), `FadeMem` (`2601.18642`), `HiMem` (`2601.06377`), `Budgeted forgetting` (`2604.02280`), `User as Engram` (`2606.19172`), `Auditable deletion` (`2607.27539`), `Bemula` (`2610.18052`), and borderline QA/math works `MemAgent` (`2507.02259`) / `Dynamic Cheatsheet` (`2504.07952`) — are tagged `agent` without qualification.
     - **Missing inline `[contrast]` tags**: §3.1 (line 199) introduces `Prompt Cache` (`2311.04934`) and `Mooncake` (`2407.00079`) without `[contrast]` despite both being `contrast` in §9; `LoCoMo` lacks `[contrast]` after §2.1; `MemOS (short)` (`2505.22101`, a vision/conceptual paper with no experiments in its abstract) is tagged `agent` instead of `non-original`.
   - *MINIMUM fix*: Ground `D6` directly in primary empirical evidence (`2610.07782`, `2609.32961`, `2606.24775`, `2608.15127`) with `2607.08032 [non-original]` only as framing; re-tag `LMCache`, `SMem`, and `MemoryBank` as `contrast` (`SGLang` as `contrast / substrate`, `MemOS 2505.22101` as `non-original`); clarify in §0.1 whether multi-session conversational/assistant memory papers are admitted for update/forgetting mechanisms (`agent-memory / dialogue` vs `contrast`); and add missing `[contrast]` inline tags in §3.1 and §2.3–§2.5.

5. **Brief-compliance asymmetry in Module 2 and taxonomy boundary overlaps (§1.2, §2.2–§2.5, §3.2)**
   - *Issue*:
     - **Module 2 breaks the brief's `3 modules × same 5 dimensions` structure**: Module 1 (§1.1–§1.5) and Module 3 (§3.1–§3.5) each have 5 subsections; Module 2 has **6** subsections (§2.1–§2.6), separating §2.2 ("Classification by memory type") from §2.4 ("Agent-specific memory-management innovations") and retitling §2.5 ("Comparison of memory paradigms") instead of "Technical advantages and disadvantages".
     - **Layer and axis mixing in `C1–C10` and `K1–K8`**: `TokenPilot` (`2606.17016`), `Self-GC` (`2607.00692`), and `Contexture` (`2611.26980`) mix across M1 (`C6`/`C9`) and M3 (`K3`), blurring harness-side context policy vs engine-side KV lifecycle. Within `C1–C10`, orthogonal axes (mechanism, control locus, target content, cache alignment) collide (`Coca-Cola` appears in both `C7` and `C8`; `ReSum` is in `C2` despite RL training like `C3`). Inside `K1–K8`, `K6` ("Semantic cache reuse — *thin*") lists plan/tool-result response caches (`Agentic Plan Caching`, `AgentSysBench`, `2607.20495`) inside the KV taxonomy rather than KV reuse.
   - *MINIMUM fix*: Fold §2.4 as a second classification table inside §2.2 (matching §1.2's mapping of the brief's 5 context operations onto `C1–C10`) and rename §2.5 to "Technical advantages and disadvantages (by memory paradigm)" so all three modules share the exact 5-section structure; separate harness-side cache-aligned context policies (`C9`) from engine-side KV mechanisms (`K3`) via explicit cross-reference; and label `K6` explicitly as *"Semantic reuse (absent at KV level; existing systems cache plans/tool results only)"*.

6. **Scoping of §4.4's central cross-cutting claim and unresolved tensions/redundancy in §5–§7**
   - *Issue*:
     - **§4.4**: Beyond mischaracterizing `AgentInfer` and omitting `KEEP` / `HeMeR`'s HF substrate, §4.4 bundles 7 clauses into a single conjunction (`(a) + (b) + (c) + one object model + one lifecycle + consistency guarantees + shared serving engine + agent workloads`), making the negative claim unnecessarily brittle, and does not clarify why `SMem` (`2609.32395`) does not satisfy end-to-end deletion consistency for serving engines (custom attention architecture, non-agent evaluation). Also `2607.08032` already frames four-layer memory compaction across KV, prompts, architectural state, and agent memory, so §4 should briefly position itself against `2607.08032`.
     - **§5–§7 framework design issues**: (i) **Design contradiction left unstated**: `C2` (`Penelope`-style suffix preservation / head eviction) and `C3` (`AKV` `drop`/`repos` and `Leyline` `splice`, where `AKV` warns retained KV leaks dropped history) **conflict directly** with `A3`/`B4`'s strict requirement that forgetting/rollback invalidate all downstream suffix KV computed with forgotten records and pass audit; (ii) **Orphaned gap `G11`**: `G11` (memory-native models with servable/deletable state: `LiveMem`, `MemT-1.0`, `HiState`) has no corresponding entry point in §7; (iii) **Redundancy & under-specification**: `B2` (memory updates as KV reconciliation) largely repeats `A2`/`A3`/`B4`/`C3` without specifying multi-writer isolation, `C4` (semantic KV reuse) is speculative without an agent KV mechanism, and `E1` does not specify how a joint fixed budget trades off prompt tokens, memory footprint/writes, and GPU/CPU KV capacity.
   - *MINIMUM fix*: Split §4.4 into two falsifiable sub-claims (engine-evaluated C–M–K integration; cross-layer deletion/rollback consistency) while distinguishing custom architectures (`SMem`) and positioning against `2607.08032`. In §7, add a short subsection/paragraph resolving the `C2/C3` (approximate suffix reuse) vs `A3/B4` (taint-tracked suffix recomputation for strict deletion/rollback) boundary, explicitly scope `G11` (either add a brief hybrid-checkpoint entry point or exclude intrinsic-state models from the Transformer KV framework), merge `B2` into `C3`/`B4` (or specify isolation semantics), move `C4` to an explicit future-work note, and define a concrete joint budget constraint in `E1`.

7. **Systematic §9 venue-rule inconsistencies and minor inventory mismatch**
   - *Issue*: §0.2 (line 23) and §9 (line 398) state venue is given wherever `"an arXiv comment, a proceedings DOI or the venue's own page gives it; otherwise 'arXiv preprint'"`. Yet **14+ papers** whose proceedings venues/DOIs appear verbatim in the project's own downloaded PDFs (`ACON` `2510.00615`: ICML 2026 PMLR 306 on page 1), wiki frontmatter (`LRAgent` `2602.01053`: `"ICML 2026 Poster"`; `MemAgent` `2507.02259`: `"ICLR 2026"`), or workspace OpenAlex files (`.aris/tmp/lit/m*_openalex.txt`: `Context-Folding` ICML 2026; `ACE` ICLR 2026; `A-MEM` NeurIPS 2025; `MemoryAgentBench` ICLR 2026; `H-MEM` EACL 2026; `Memp` Findings of ACL 2026; `Neuromem` ICML 2026; `KVCOMM` NeurIPS 2025; `KVFlow` NeurIPS 2025; `ThunderAgent` ICML 2026; `Q-KVComm` ICMSCI 2026) are all labeled `arXiv preprint`. In addition, both `2507.02259` and `2609.32521` share the identical short name `MemAgent` in §9, and §0.2 claims `"167 paper pages, one for every paper cited here"` while §9 lists 165 cited papers (164 table rows + 1 venue-only entry).
   - *MINIMUM fix*: Populate the verified proceedings venues from the PDFs/OpenAlex outputs in §9, disambiguate the two `MemAgent` short names (e.g., `MemAgent (Yu)` vs `MemAgent (Wei)`), and reconcile the paper-page count statement in §0.2 (`165 cited papers; 167 wiki pages` if two un-cited/extra pages remain, or remove extras).

---

### Claims Verified as Correct

Spot-checked directly against `research-wiki/papers/*.md` abstracts/enrichments and extracted PDF text in `.aris/tmp/txt/*.txt` (>25 claims verified):

1. **Penelope (`arXiv:2611.00391`) — §0.3, §3.3.1**: Correctly identified and disambiguated from `arXiv:2607.25915`; head-of-history eviction keeping shared prefix + suffix in SGLang; TraceLab `≈132K` median / `79% >64K` and Claude Code `≈15.6K` shared prefix; `1.14x` at 8K and `2.93x` at 128K on Qwen3-8B H100; `-60%` mean TTFT / `-37%` JCT GPU-only and `-76%` / `-60%` GPU–CPU vs SGLang.
2. **KVTether (`arXiv:2609.39819`) — §0.3, §3.3.2**: Correctly identified; `Active`/`Suspended`/`Discarded` states; `36.3%` zombie KV in LMCache; `71.0–95.0%` wrong-direction LRU evictions; `28.1%` (LMCache) and `39.8%` (MORI) vs `82.8%` theoretical hit ratio; `37.6%` / `34.6%` prefill share; `up to 26.3% / 17.4%` (`16.5% / 12.4%` body averages) latency reduction; `40.0% / 33.2%` avg estimated cost reduction.
3. **AgentKVShift (`arXiv:2607.21604`) — §0.3, §3.3.3**: Correctly identified, including explicit flagging of the `2026-05-15` publication-date vs `2607` ID anomaly; probe-estimated offset + token-wise residual correction; `10–30%` vs `45–55%` refresh (`up to 5x` more recompute); `2–3.5x` prefill speedup on one A100; `>2x` F1 under 2/4-bit quantization.
4. **Cache Engineering / AKV (`arXiv:2610.28577`) — §0.3, §3.3.4**: Correctly identified; `append`/`drop`/`repos`, history dependence, stateless-API/stateful-server AKV; `1.85x` trim cost and `-7%` cost / `-5` pts summary on GPT-OSS-120B (100 BrowseComp-Plus tasks); `+1.7` pts, `-27.7%` cost, `1.2x` throughput, `1.5x` P95 latency, `-7.1%` RSI gain, plus the caveat that retained KV may preserve dropped-history information.
5. **Continuum (`arXiv:2511.02230`) — §3.3.5**: Verified abstract `>8x` average JCT gain vs body `8.18x` real SWE-agent H100 run and `1.12–3.66x` emulated delay reduction.
6. **Context-Folding / FoldGRPO (`arXiv:2510.11967`) — §1.3**: Verified `62.0%` BrowseComp-Plus and `58.0%` SWE-Bench Verified at 32K vs 327K baselines, and `+20.0` / `+8.8` RL point gains (`0.620 - 0.420`, `0.580 - 0.492`), plus KV rollback to branch point.
7. **Don't Break the Cache (`arXiv:2601.06007`) — §1.3**: Verified `41–80%` cost savings, abstract `13–31%` TTFT improvement vs Table 2 `6.1%–22.9%` and `-8.8%` (GPT-4o full-context) / `-2.9%` (Gemini 2.5 Pro) regressions, and MCP tool-definition invalidation.
8. **The Complexity Trap (`arXiv:2508.21433`, NeurIPS 2025) — §1.3**: Verified hybrid `-7%` vs masking / `-11%` vs summarization, `7.2%` summary share, and `10x` API cache-hit discount.
9. **ACON (`arXiv:2510.00615`) — §1.3**: Verified `26–54%` peak token reduction and up to `46%` improvement for smaller LMs.
10. **Beyond Token Savings (`arXiv:2609.32961`) — §1.5.1**: Verified `≈35,000` runs (`SWE-bench Verified`, `Terminal-Bench`), `1/3` tokens causing `20–80%` longer wall-clock time.
11. **Squeez (`arXiv:2604.04979`) — §1.4 C7**: Verified `92%` input-token removal at `0.86` recall.
12. **Same Simulation (`arXiv:2610.26836`) — §1.4 C7** & **Context Injection (`arXiv:2610.20633`) — §1.5.3**: Verified `-11.3 / -7.9` accuracy points (GPT-5.1/5.2) and `20/20` seeds failure on 400-step ledger.
13. **MemOS (`arXiv:2507.03724`) — §2.3**: Verified LoCoMo judge `75.80` vs Memobase `72.01` & Mem0 `64.57`, F1 `45.27` vs `50.18`, `91.4%` TTFT reduction in HF Transformers KV-injection experiment.
14. **AgeMem (`arXiv:2601.01885`, ACL 2026) — §2.3**: Verified `41.96%` (Qwen2.5-7B), `54.31%` (Qwen3-4B), `+4.82` / `+8.57` gains over best baselines, and `3.1–5.1%` prompt-token savings.
15. **Mem0 (`arXiv:2504.19413`) — §2.3** & **A-MEM (`arXiv:2502.12110`) — §2.3**: Verified `26%` J gain, `91%` p95 latency, `>90%` token cost, `72.90` full-context J (`Mem0`); `~1,200` tokens/op and `27.02 → 9.65` F1 ablation (`A-MEM`).
16. **Aborted but Not Forgotten (`arXiv:2608.15939`) — §4.3 D3, §5 P7**: Verified `25 of 63` audited cells flip protected effect with attacker tokens absent from served requests in all `63`, closed by cache rebuild or transaction-local restoration.
17. **Bemula (`arXiv:2610.18052`) — §2.6.3** & **Persistent Q4 KV (`arXiv:2603.04428`) — §2.5, §3.4 K7**: Verified `≤1.5%` forget pass rate across 6 systems / 3 backbones (`Bemula`), and `up to 136x` TTFT / `4x` capacity / `-0.7% to +3.0%` perplexity (`2603.04428`).
18. **Octopus (`arXiv:2611.06956`) — §3.4 K1, §4.2**: Verified `89.6%` KV hit rate and exact limitations quote `"mounted KV pages are reclaimed at episode end"`.
19. **HEAR (`arXiv:2610.06597`) — §7.1 A2**, **Evolving Infra (`arXiv:2611.12304`) — §3.2 K8**, **KVFlow (`arXiv:2507.07400`) — §3.2 K1**, **TokenCake (`arXiv:2510.18586`) — §3.2 K2**, **TokenDance (`arXiv:2604.03143`) — §3.5.2**: Verified `2.23x` lower median TTFT on SCBench (`HEAR`), `14x` P95 TTFT reduction vs Dynamo (`Evolving Infra`), `up to 2.19x` vs SGLang (`KVFlow`), `up to -47.06%` latency (`TokenCake`), and `11–17x` storage compression (`TokenDance`).
20. **Persistent memory in MAS (`arXiv:2610.07782`) — §2.6.4**, **PACE (`arXiv:2611.10240`) — §3.5.4**, **Keepalive (`arXiv:2607.19214`) — §3.2 K2**, **LatentRemedy (`arXiv:2610.18014`) — §3.4 K5**, **AgentSysBench (`arXiv:2608.15127`) — §3.2 K6**, **TraceRetain (`arXiv:2606.29178`) — §2.4**, **RPMem (`arXiv:2609.23466`) — §2.4**, **Oblivion (`arXiv:2604.00131`) — §2.4**, **MemAgent (`arXiv:2609.32521`) — §2.4**: All cited numbers verified verbatim against wiki abstracts.

---

### Memory Update

Suspicions and follow-up checks for Round 2/4:
- **Remaining abstract-only citations not yet individually spot-checked**: Verify numeric claims from `MemT-1.0` (`2610.26825` `1.86x / 66x`), `User as Engram` (`2606.19172` `~33,000x`), `MORI` (`2606.00866` `+64% / -72%`), `DualPath` (`2602.21548` `1.87x / 1.96x`), `Leyline` (`2606.01065` `+11.2 pts / -241 ms`), `SmoothAgent` (`2607.00151` `11.9x`), `ReFold` (`2610.07863` halved KV), `Coca-Cola` (`2611.06500` `70.01–89.24%`), `RR-Evict` (`2609.32278` `-75.4%`), `CacheScout` (`2608.14624` `+10–18 pts`), `KVCOMM` (`2510.12872` `>70% / 7.8x`), `PolyKV` (`2604.24971` `19.8 GB → 0.45 GB`), `Q-KVComm` (`2512.17914` `5–6x`), `MemDecay` (`2607.10582` `148–189` vs `14–16`), `CWL` (`2606.11213` `89 tasks / 80M`), `ARC` (`2601.12030` `+11%`), `AWM` (`2409.07429` `24.6% / 51.1%`), `Reflexion` (`2303.11366` `91%`), `Zep` (`2501.13956` `94.8% vs 93.4%`), `FadeMem` (`2601.18642` `45%`), `LRE` (`2606.20954` `93%`), `AMV-L` (`2603.04443` `3.1x / 4.4x`), `Agentic Plan Caching` (`2506.14852` `50.31% / 27.28%`), `Hierarchical procedural memory` (`2512.18950` `2,851 → 187`), `Consolidation epistemics` (`2609.33013` `ρ = -0.24`), and `Auditable deletion` (`2607.27539` `6/8 <2%`).
- **Two extra files in `research-wiki/papers/`**: Identify which 2 of the 167 wiki files are not in §9's 165 cited papers (e.g., check `notes/` or `research-wiki/log.md`), and verify whether the 4 fallback-enriched **F** pages (`Mem0`, `A-MEM`, `Don't Break the Cache`, `Context-Folding`) + 2 unenriched **F** stubs (`AgentInfer`, `Model-driven context management`) hide any subtle body-vs-abstract discrepancies beyond `AgentInfer` and `2611.34147`.
- **Re-check after edits**: Verify that resolving the `C2/C3` vs `A3/B4` design tension, updating `AgentInfer`/`Plans Fade Fast`/`HeMeR`, cleaning up §0.1/§9 role tags (`agent` vs `contrast` vs `non-original`) and OpenAlex/PDF venues, and merging Module 2 back to 5 dimensions do not introduce broken cross-references (`§2.4` → `§2.2`, `B2`, `G11`).

</details>

### Actions Taken
- Verified every reviewer lead against the PDF text or the arXiv API before using it. AgentInfer's KV pre-computation (PDF p.9), "unchanged suffix" (2611.34147), and HeMeR's PyTorch/Transformers/PEFT substrate (appendix) were all confirmed. All 17 suggested arXiv papers exist; DOI-only items (LaMAR, the EMNLP memory-security survey) were not added.
- §1: added U-Fold (C4), Context Language Models (C5), AgentDiet and Recursive Language Models (C6); listed Coca-Cola only under C8; added a note on the taxonomy's axes and the C9/C6 versus K3/K4 split. Rewrote the Plans Fade Fast statements to keep its two findings separate; changed "unchanged part" to "unchanged suffix". Expanded the contamination pain point with AgentDiet, MemoryDojo and TrustMem, keeping "thin" for tool returns.
- §2: restructured to exactly five subsections (classification now has (a) type, (b) representation, (c) the brief's five innovations); added MemRL, DPPM, TrustMem, MemoryDojo and KEEP; added HeMeR's evaluation substrate and KEEP as M–K evidence in §2.5.
- §3: inline `[contrast]` for Prompt Cache and Mooncake; SGLang marked as substrate; K3 restricted to engine-side work with cross-references; K5 adds KEEP, Cache-to-Cache and LCGuard; K6 relabelled "absent at the KV level"; ids for ProphetKV, H2O and SnapKV marked `[contrast]`; ThunderAgent cited in K1.
- §4: corrected the AgentInfer row (C–K pre-computation; memory for drafting only); added the KEEP row and the HeMeR substrate note; grounded D6 in primary benchmarks (`[non-original]` survey only as framing); split §4.4 into Claim 1 (joint governance in a serving engine) and Claim 2 (cross-layer deletion/rollback consistency), with SMem's status and a positioning statement against 2607.08032.
- §6/§7: G1, G9 and G11 rows updated; merged B2 into C3 with versioned-object isolation; added B4 (memory-native state as a checkpointed tier, for G11); new §7.4 "approximate reuse versus strict deletion" (taint tracking, strict objects, SMem as the architectural option); moved semantic KV reuse to §7.6 future work; E1 now defines a joint budget (W, B_KV, B_M) and audit metrics.
- §0/§9: §0.1 defines the `dialogue` role and the exclusions (general KV compression and serving layers as contrast; products not cited); §9 roles updated (LMCache, SMem, MemAgent long-context, Dynamic Cheatsheet → contrast; SGLang → substrate; MemOS vision paper → non-original; 21 conversation-evaluated memory systems → agent (dialogue-evaluated)). The venue rule now also accepts arXiv journal-ref and camera-ready PDFs; ACON, LRAgent, MemAgent, KEEP, AgentDiet and Cache-to-Cache have venues; nine proceedings DOIs were added; OpenAlex-only venues are shown as "arXiv preprint (OpenAlex lists …)". MemAgent names disambiguated; page counts reconciled (181 wiki pages = 180 cited + 1 namesake).
- Wiki: 14 newly cited papers synced; AgentInfer and 2611.34147 pages being enriched from full text. Mechanical number check re-run: clean.

### Status
- Continuing to Round 2. Difficulty: medium. Reviewer backend: Cursor bridge (Gemini), same thread.
- Additional self-correction found while fixing: KEEP (2602.23592) is implemented on top of vLLM (PDF "Implementation"), so it is not "outside a serving engine"; §2.5, §4.2 and §4.4 corrected, and KEEP marked F.

## Round 2 (2026-11-28)

### Assessment (Summary)
- Score: 8/10 (up from 7)
- Verdict: almost
- Key criticisms: KEEP and CLM's Suffix Cache Reuse not propagated to §3.5, §4.2 and G4; KEEP wiki stub; inline role tags missing (LMCache, MemAgent long-context, Dynamic Cheatsheet, MemOS vision paper); §0.1 used "dialogue" while §9 used "agent (dialogue-evaluated)"; SeKV named but not cited; borderline role assignments (ChronoMem, Neuromem); §0.2 and §9 venue rules disagreed and OpenAlex proceedings URLs were not used uniformly; "22 core pages" was stale; KEEP's single-GPU scope; optional DOI-only papers (LaMAR, a memory-security survey).

### Reviewer Raw Response

<details>
<summary>Click to expand full reviewer response</summary>

Score: 8/10
Verdict: almost

Round 1's core factual, structural, and conceptual flaws were genuinely fixed: `AgentInfer` (`2512.18337`), `Plans Fade Fast` (`2606.22953`), and `2611.34147` (`"unchanged suffix"`) are now accurate and enriched in the wiki; Module 2 now has the required five-dimension structure (`§2.1–§2.5`) with clean internal cross-references (`§0.4`, `§2.4`, `§6 G8/G11`) and no broken `§7` entry-point numbering; `D6` is grounded in primary benchmarks; `§4.4` is split into two falsifiable claims positioned against `2607.08032`; and `§7.4` resolves the approximate-reuse vs strict-deletion conflict via taint tracking and strict objects. Four concrete sets of remaining issues keep this at `almost`.

### Ranked Remaining Weaknesses

1. **Incomplete propagation of `KEEP` (`arXiv:2602.23592`) and `Context Language Models` (`arXiv:2609.37725`) across §1, §3, §4, and §6**
   - *Issue*:
     - **`KEEP` omitted from §3.5 and `G4`, contradicting §2.5.2 / §4.2 / §4.4**: §2.5.2 (line 192), §4.2 (line 307), and §4.4 (line 326) establish that `KEEP` stores memory as KV on top of vLLM. Yet **§3.5.1** (line 272) still states `"Only MemOS (outside a serving engine) and HeMeR (embodied agents) give memory tiers a KV representation"`, **§3.5.6** (line 278) omits `KEEP` (and `HeMeR`) when stating no engine exposes an API to update/invalidate memory KV, and **§6 `G4`** (line 361) lists only `MemOS`, `AgentKVShift`, and `HeMeR`. In addition, `research-wiki/papers/yang2026_keep_kvcachecentric_memory.md` remains an unpopulated `_TODO._` stub even though `KEEP` is marked depth **F** in §9.
     - **`CLM`'s `Suffix Cache Reuse (SCR)` omitted**: `Context Language Models` (`2609.37725`) was added only to §1.2 `C5` as `(context as a file)`. Its co-designed **Suffix Cache Reuse** mechanism in SGLang (`-35%` server-side compute at matched performance, in `shao2026_context_language_models.md`) is absent from §1.2 `C9`, §3.2 `K4`, and §4.2, missing a direct engine-side C–K co-design parallel to `2611.34147`, `Leyline`, and `AKV`.
   - *MINIMUM fix*: Add `KEEP (2602.23592; vLLM)` to §3.5.1, §3.5.6 (noting single-agent scope with no deletion API), and §6 `G4`; enrich `yang2026_keep_kvcachecentric_memory.md` from its PDF; and cite `CLM + SCR (2609.37725)` in §3.2 `K4`, §4.2, and the cross-reference note in §1.2 (`C5`/`C9`).

2. **Residual role-tag and inline `[contrast]`/`[non-original]` inconsistencies (§0.1, §2, §3, §9)**
   - *Issue*:
     - **Missing inline markers after §9 reclassifications**: `LMCache` (`2510.09665`) is now `contrast` in §9 (line 483), yet appears without `[contrast]` in §3.1 (line 206), §3.2 `K8` (line 227), and §3.4 `K1` (line 261). Likewise, `MemAgent (2507.02259)` and `Dynamic Cheatsheet (2504.07952)` are now `contrast` in §9 (lines 456, 464) but lack `[contrast]` in §2.1 (line 135) and §2.2(c) (line 161); `MemOS (vision paper, 2505.22101)` is now `non-original` in §9 (line 459) but lacks `[non-original]` in §2.1 (line 134).
     - **Terminology and unindexed example in §0.1**: §0.1 (line 14) writes `"they are marked dialogue in §9"`, whereas §9 (line 422 and table rows) uses `agent (dialogue-evaluated)`. §0.1 (line 14) also names `SeKV` alongside `H2O` and `SnapKV` as excluded `[contrast]` examples, but unlike `H2O` and `SnapKV`, `SeKV` (`arXiv:2606.31145`, present in `.aris/tmp/lit/x_openalex.txt`) is not listed in §9.
     - **Inconsistent `agent (dialogue-evaluated)` vs `contrast` / `agent` boundaries in §9**: `DPPM` (`2610.11776`, personalization on `PersonaMem-v2`/`PrefEval` with no agent loop) and `User as Engram` (`2606.19172`, per-user personalization) are tagged `agent (dialogue-evaluated)` rather than `contrast`, whereas `ChronoMem` (`2607.27773`, evaluated on `"long-horizon conversational benchmarks"`) and `Neuromem` (`2602.13967`, evaluated on `LoCoMo`/`LongMemEval`/`MemoryAgentBench`) remain plain `agent`.
   - *MINIMUM fix*: Align §0.1 wording to `"agent (dialogue-evaluated)"`; add inline `[contrast]` / `[non-original]` tags on `LMCache`, `MemAgent (2507.02259)`, `Dynamic Cheatsheet`, and `MemOS (2505.22101)`; either add `SeKV` (`2606.31145`) to §9 as `contrast` or drop it from §0.1's parenthetical; and align `DPPM`, `User as Engram`, `ChronoMem`, and `Neuromem` consistently with §0.1.

3. **Contradictory venue rules between §0.2 and §9, plus stale enriched-page count in §0.2**
   - *Issue*:
     - §0.2 (line 23) still gives the old venue rule (`"arXiv comment, a proceedings DOI or the venue's own page"`), directly contradicting §9 (line 422), which adds `"journal-ref"`, `"camera-ready PDF"`, and `"arXiv preprint (OpenAlex lists …)"`. §9 also applies OpenAlex venues inconsistently: entries like `A-MEM`, `KVFlow`, `H-MEM`, `Memp`, `KVCOMM`, `Q-KVComm`, `TrustMem`, and `U-Fold` promote OpenAlex DOIs directly into the Venue column, whereas `Context-Folding`, `ACE`, `MemoryAgentBench`, `ThunderAgent`, and `Neuromem` are hedged as `"arXiv preprint (OpenAlex lists …)"` even though `.aris/tmp/lit/m*_openalex.txt` supplies direct `mlresearch/v306` (ICML 2026) and `proceedings.iclr.cc` (ICLR 2026) proceedings links.
     - While the `181 paper pages: 180 cited (179 arXiv + 1 DOI-only) + 1 namesake` count in §0.2 (line 24) matches §9 (180 `| arXiv:` rows + 1 venue-only entry = 181 entries, with `2607.25915` as the namesake), line 24 still reads `"the 22 core pages are enriched from full text"`, conflicting with line 22 (`"24 papers marked F in §9"`), the enrichment of `AgentInfer` and `2611.34147`, and `KEEP`'s unenriched wiki stub.
   - *MINIMUM fix*: Update §0.2 (line 23) to match §9 (line 422), apply the OpenAlex/proceedings-URL convention uniformly across §9, and update line 24's `"22 core pages"` once `KEEP` is enriched.

4. **Minor scoping refinement on `KEEP` in §4.4 and remaining DOI-only exclusions**
   - *Issue*: In §4.4 Claim 1 (line 326), `KEEP` is described as implemented inside vLLM `"for single embodied agents"`. Reading `literature/pdfs/2602.23592.pdf` (§5–§6) confirms it runs single-request embodied planning on one A6000 GPU via custom `prefill_layer`/`torch.cuda()` offload hooks—not multi-tenant shared prefix caching under concurrent eviction—which is worth stating explicitly so Claim 1's `"shared, multi-tenant serving engine"` qualifier is airtight. Separately, two non-arXiv works flagged in Round 1 (`LaMAR`, *ASE 2026*, `doi:10.1145/3832783.3837423`; and *A Survey on Long-Term Memory Security in LLM Agents*, *EMNLP 2026*, `doi:10.18653/2026.emnlp-main.2296`) remain excluded solely because the workflow avoided DOI-only ingest even though `ACL 2026 PACE` is already included via OpenAlex DOI.
   - *MINIMUM fix*: Clarify `KEEP`'s single-request, single-GPU vLLM evaluation in §4.4 Claim 1, and optionally mention `LaMAR` (`K5`) and the EMNLP 2026 security survey (`§2.5.3` `[non-original]`) if DOI-only entries are permitted alongside `ACL 2026 PACE`.

---

### Claims Verified as Correct

**Checks of Round 1 fixes & structural integrity:**
- **Module 2 restructure & cross-references (`SURVEY.md`)**: Now has exact 5 subsections (`§2.1–§2.5`), matching Modules 1 and 3 (`§2.2(a)/(b)/(c)`, `§2.4`, `§2.5`). All cross-references (`§0.4`, `§2.4 → §2.5`, `§6 G8/G11 → §2.5.5/§2.5.6`, `§7.2 B1–B4`, `§7.3 C3 → B3`, `§7.4 → A3/B3`, `§7.5 → §7.1–§7.4`) resolve cleanly with no broken pointers.
- **Inventory count (`§0.2`, `§9`)**: Verified `180` `| arXiv:` table rows + `1` DOI-only entry (`ACL 2026 PACE`) = `181` entries (`180` cited + `1` disambiguation namesake `2607.25915`), matching the `181` files in `research-wiki/papers/` (`180` arXiv + `1` `arxiv: null`).
- **`AgentInfer` (`2512.18337`, §4.2, §4.4)**: Verified updated text matches `lin2025_towards_efficient_agents.md` (`AgentCompress` asynchronously pre-computes KV of reconstructed context; `AgentSAM` uses cross-session memory only for speculative-decoding drafts; `AgentSched` does KV-aware scheduling).
- **`Model-driven compaction` (`2611.34147`, §1.3, §4.1)**: Verified `GPT 6.1` `21% → 56%`, Kimi `41%` fewer input tokens, and `"unchanged suffix"` KV reuse cutting prefill up to `15%` (`devoto2026_letting_models_manage.md`).
- **`Plans Fade Fast` (`2606.22953`, §1.4, §1.5.4)**: Verified verbatim against `mehta2026_plans_fade_fast.md` (`4.1x` contrast decay on Llama-3.1-70B in replay pairing vs `56.7% → 22.0%` naive eviction where keeping only the plan fails to recover the gap).
- **`HeMeR` (`2611.16487`, §2.5.2, §4.2, §4.4)** & **`D6` (`§4.3`)**: `HeMeR`'s PyTorch + HF Transformers + PEFT substrate is accurately stated, and `D6` now rests on primary benchmarks with `2607.08032` properly marked `[non-original]`.

**Newly added papers & remaining Memory-Update spot-checks (>25 claims verified against PDF/wiki abstracts):**
1. **`KEEP` (`arXiv:2602.23592`) — §2.5.2, §4.2**: Verified directly in `literature/pdfs/2602.23592.pdf` (`~2.8K` lines on vLLM, one A6000 per model, `2.68x` speedup vs text-based memory on ALFRED at 40 segments on 32B, `+4.13%` SR and `1.90x` TTFT reduction vs CacheBlend on 32B INT4).
2. **`CLM` (`arXiv:2609.37725`) — §1.2 C5**: Context treated as a file (`shao2026_context_language_models.md`).
3. **`AgentDiet` (`arXiv:2509.23586`) — §1.2 C6, §1.5.3**: Removes useless/redundant/expired trajectory content for `39.9%–59.7%` fewer input tokens at unchanged performance (`xiao2025_reducing_cost_llm.md`).
4. **`MemoryDojo` (`arXiv:2611.09721`) — §1.5.3**: All five tested memory systems susceptible to cross-session memory poisoning (`yang2026_memorydojo_benchmarking_poisoning.md`).
5. **`TrustMem` (`arXiv:2606.25161`) — §1.5.3**: Memory updates can omit, corrupt, or hallucinate content (`yang2026_trustmem_learning_trustworthy.md`).
6. **`DPPM` (`arXiv:2610.11776`) — §2.2(b)**: Fuses an Evidence path and a Delta path into history-conditioned LoRA adapters (`chen2026_dppm_dualpath_parametric.md`).
7. **`U-Fold` (`arXiv:2601.18285`) — §1.2 C4, §1.5.4**: Identifies irreversible loss of fine-grained constraints and intermediate facts in prior folding methods (`su2026_ufold_dynamic_intentaware.md`).
8. **`Cache-to-Cache` (`arXiv:2510.03215`) — §3.2 K5, §6 G9**: Projects and fuses one model's KV cache into another's (`fu2025_cachetocache_direct_semantic.md`).
9. **`LCGuard` (`arXiv:2605.22786`) — §3.2 K5, §7.4**: Guards against sensitive-content reconstruction through shared KV (`asif2026_lcguard_latent_communication.md`).
10. **`MemRL` (`arXiv:2601.03192`) — §2.1, §4.2**: Runtime RL on episodic memory without weight updates (`zhang2026_memrl_selfevolving_agents.md`).
11. **`Recursive Language Models` (`arXiv:2512.24601`) — §1.2 C6**: Treats long prompts as an external environment with programmatic recursive self-calls (`zhang2025_recursive_language_models.md`).
12. **`ProphetKV` (`2602.02579`), `H2O` (`2306.14048`), `SnapKV` (`2404.14469`)**: Verified `[contrast]` RAG/general-eviction baselines (`wang2026_prophetkv_userquerydriven_selective.md`, `zhang2023_h2o_heavyhitter_oracle.md`, `li2024_snapkv_llm_knows.md`).
13. **Previously unchecked numeric claims verified verbatim**: `MemT-1.0` (`2610.26825`: `1.86x` speedup, `66x` less storage at 128K), `User as Engram` (`2606.19172`: `~33,000x` smaller footprint), `MORI` (`2606.00866`: `+64%` throughput, `-72%` p90 TTFT), `DualPath` (`2602.21548`: `1.87x` offline / `1.96x` avg online, SIGCOMM 2026 DOI), `Leyline` (`2606.01065`: `+11.2 pp` hit rate, `-241 ms`), `SmoothAgent` (`2607.00151`: `11.9x` TTFT), `ReFold` (`2610.07863`: halves KV memory), `Coca-Cola` (`2611.06500`: `70.01%–89.24%` tokens), `RR-Evict` (`2609.32278`: `-75.4%` P99 TTFT), `CacheScout` (`2608.14624`: `+10–18` points), `KVCOMM` (`2510.12872`: `>70%` reuse, `7.8x`), `PolyKV` (`2604.24971`: `19.8 GB → 0.45 GB`), `Q-KVComm` (`2512.17914`: `5–6x`), `MemDecay` (`2607.10582`: `148–189` vs `14–16` steps), `CWL` (`2606.11213`: `89` tasks / `80M` tokens), `ARC` (`2601.12030`: `+11%` BrowseComp-ZH), `AWM` (`2409.07429`: `24.6% / 51.1%`), `Reflexion` (`2303.11366`: `91%` HumanEval), `Zep` (`2501.13956`: `94.8% vs 93.4%`), `FadeMem` (`2601.18642`: `45%` storage), `LRE` (`2606.20954`: `93%` accuracy), `AMV-L` (`2603.04443`: `3.1x / 4.4x`), `Agentic Plan Caching` (`2506.14852`: `50.31% / 27.28%`), `Hierarchical procedural memory` (`2512.18950`: `2,851 → 187`), and `Auditable deletion` (`2607.27539`: `6/8` records `<2%` perplexity).

---

### Memory Update

For Round 3/4:
- Confirm `KEEP` is propagated into `§3.5.1`, `§3.5.6`, and `§6 G4`, its wiki page (`yang2026_keep_kvcachecentric_memory.md`) is enriched, and `CLM`'s `Suffix Cache Reuse (SCR)` is represented in `§3.2 K4` and `§4.2`.
- Confirm inline `[contrast]`/`[non-original]` tags (`LMCache`, `MemAgent 2507.02259`, `Dynamic Cheatsheet`, `MemOS 2505.22101`), the `§0.1` `"dialogue"` vs `"agent (dialogue-evaluated)"` wording, `SeKV`, and borderline `DPPM` / `User as Engram` / `ChronoMem` / `Neuromem` classifications are reconciled.
- Confirm `§0.2` and `§9` state one consistent venue rule and accurate enriched-page count (`24` vs `22`).
- Spot-check remaining minor numeric citations not yet inspected in `§1–§3` (`Mem-α`, `Memp`, `Memory-R1`, `G-Memory`, `LightMem`, `Oblivion` `120K`, `Contexture` `64%`, `Evolving Infra` `256 GB300`, `TOPAS`, `HiState`, `Bursts 2611.13412` `≈10%`, `Renewal Law 2611.08902`, `MORTIS`, `Nexus`).

</details>

### Actions Taken
- KEEP added to §3.5 item 1 and item 6 (its vLLM memory interfaces handle updates for one embodied agent; neither KEEP nor HeMeR defines deletion) and to G4. KEEP wiki page enriched from full text. §4.4 Claim 1 now states KEEP's evaluation scope (one A6000 per model, single-agent embodied planning, no reported multi-tenant or concurrent serving); a grep of the PDF for concurrency or multi-tenant terms found nothing.
- CLM's Suffix Cache Reuse (35% less server-side compute than standard SGLang at matched performance, from the abstract) added to K4, to the §4.2 C–K list, and to the §1.2 note.
- Inline `[contrast]` for LMCache (§3.1, K8, §3.4), MemAgent 2507.02259 (§2.1) and Dynamic Cheatsheet (§2.2c); `[non-original]` for the MemOS vision paper (§2.1). §0.1 now says `agent (dialogue-evaluated)` and groups personalization memory (DPPM, User as Engram) there. SeKV dropped from §0.1 because it is not cited. ChronoMem and Neuromem re-tagged as dialogue-evaluated.
- §0.2 and §9 now share one venue rule. Proceedings PDF URLs reported by OpenAlex (PMLR v306, proceedings.iclr.cc) are counted as the venue's own record, giving Context-Folding, Neuromem and ThunderAgent ICML 2026, and ACE and MemoryAgentBench ICLR 2026. No "OpenAlex lists" hedges remain. Enriched-page count updated to 25.
- LaMAR (ASE 2026, DOI-only, abstract via OpenAlex) added to K5 and §9 and ingested in the wiki. The EMNLP memory-security survey was not added: it is non-original and the survey already marks security evidence as thin with primary papers (MemoryDojo, TrustMem).
- Counts: 182 wiki pages = 181 cited (179 arXiv + 2 DOI-only) + 1 namesake. Number check clean apart from known false positives (section numbers, DOIs).

### Status
- Continuing to Round 3. Difficulty: medium.

## Round 3 (2026-11-28)

### Assessment (Summary)
- Score: 9/10 (up from 8)
- Verdict: almost
- Key criticisms: §5 P5 still said KV-form memory exists only outside engines (contradicting the KEEP edits); §4.2 M–K list lacked KEEP and SMem's `[contrast]` tag; G9 pointed to K6 instead of K5–K6; §0.2's full-text count (24 F rows vs "25 core pages enriched from full text") was inconsistent, and the agent-native memory page was still a stub.

### Reviewer Raw Response

<details>
<summary>Click to expand full reviewer response</summary>

Score: 9/10
Verdict: almost

All four Round-2 weaknesses were genuinely resolved rather than sidestepped: `KEEP` (`arXiv:2602.23592`) is now propagated into `§3.5.1`, `§3.5.6`, `§4.4` (including its single-A6000, single-agent scope), and `§6 G4`, with `research-wiki/papers/yang2026_keep_kvcachecentric_memory.md` enriched from PDF; `CLM`'s `Suffix Cache Reuse` (`arXiv:2609.37725`) is added to the `§1.2` note, `§3.2 K4`, and `§4.2`; inline `[contrast]`/`[non-original]` tags (`LMCache`, `MemAgent 2507.02259`, `Dynamic Cheatsheet`, `MemOS 2505.22101`), `§0.1` (`agent (dialogue-evaluated)` plus personalization works), and `ChronoMem`/`Neuromem` roles are reconciled; `§0.2` and `§9` now share a single venue rule with uniform OpenAlex proceedings records (no `"OpenAlex lists"` hedges remain); and `LaMAR` (`ASE 2026`, DOI `10.1145/3832783.3837423`) is integrated into `K5`, `§9`, and the wiki.

Re-reading `§4.4`, `§5`, `§6`, and `§7` as a whole shows high internal consistency overall—Claim 1 and Claim 2 in `§4.4` are tightly bounded, `§7.4` cleanly resolves the `§7.3 C2/C3` vs `§7.1 A3`/`§7.2 B3` conflict via taint tracking and strict objects, `B4` covers `G11`, and every `A1–A3` / `B1–B4` / `C1–C3` / `E1` / `G1–G12` / `P1–P12` / `D1–D6` cross-reference resolves cleanly—leaving only **one substantive stale statement in `§5 P5`** and **one minor `§0.2`/`§9`/wiki depth-count discrepancy** before `ready`.

### Ranked Remaining Weaknesses

1. **Stale contradiction in `§5 P5` against Round-2 `KEEP` edits (plus two minor coupling/gap cross-reference nits in `§4.2` and `§6 G9`)**
   - *Issue*:
     - **`§5 P5` (line 343)** still states `"Memory retrieval is re-encoded on every use; KV-form memory exists only outside engines | M→K | 2607.21604; 2507.03724"`. That directly contradicts `§2.5.2` (line 193), `§3.5.1` (line 274), `§3.5.6` (line 279), `§4.4` Claim 1 (line 326), and `§6 G4` (line 361), which explicitly state `KEEP (2602.23592)` stores memory as KV *inside vLLM* (albeit only for single-agent embodied planning without deletion or multi-tenant sharing).
     - Two small sibling omissions in the surrounding synthesis: the `**M–K**` prose list in `§4.2` (line 299) omits `KEEP` even though `KEEP` appears in the table two lines below (line 307), and lists `SMem` without `[contrast]`; and `§6 G9` (line 366) points to `"§3.2 K6, P5"` for `"Semantic (non-identical) KV reuse and cross-task migration"`, even though `KVCOMM`, `KVCMAS`, `LatentRemedy`, and `Cache-to-Cache` sit in **`K5`** (`K6` is response/plan caching only).
   - *MINIMUM fix*: Update `§5 P5` to `"Memory retrieval is re-encoded on every use; engine-resident KV-form memory exists only for single-agent embodied planning without deletion or multi-tenant governance"` (citing `2607.21604; 2507.03724; 2602.23592; 2611.16487`), add `KEEP` (and `SMem [contrast]`) to the `**M–K**` list in `§4.2`, and cite `§3.2 K5–K6, P5` in `§6 G9`.

2. **Full-text reading depth (`24` in `§0.2` / `§9`) vs enriched wiki-page count (`25` in `§0.2` / `research-wiki/papers/`)**
   - *Issue*: `SURVEY.md` `§0.2` line 22 states `"Full text (PDF) read in part for the 24 papers marked **F** in §9"`, whereas `§0.2` line 24 states `"the 25 core pages are enriched from full text"`. Checking `§9` against `research-wiki/papers/` shows why they disagree: `§9` marks **24** rows `F`, while **25** wiki pages have populated full-text sections because `SMem` (`2609.32395`, `wang2026_memory_cache_exact.md`) and `Bemula` (`2610.18052`, `xie2026_can_agents_forget.md`) are enriched from full text in the wiki yet marked **`A`** in `§9` (lines 568, 583), whereas `Agent-native memory study` (`2606.24775`, `zhou2026_are_ready_agentnative.md`) is marked **`F`** in `§9` (line 541, and summarized under `"Representative work in detail (full text read)"` in `§2.3`) yet remains an unpopulated `_TODO._` stub in `research-wiki/papers/`.
   - *MINIMUM fix*: Enrich `zhou2026_are_ready_agentnative.md` from its PDF, and either update `SMem` and `Bemula` to `F` in `§9` (setting both line 22 and line 24 to `26`) or explicitly note in `§0.2` why the count of `F`-marked rows (`24`) differs from the enriched wiki pages (`25`, including 2 seeded full-text summaries from `native_memory`).

---

### Claims Verified as Correct

**Verification of Round-2 fixes & cross-section consistency:**
- **`KEEP` (`arXiv:2602.23592`)**: `§3.5.1`, `§3.5.6`, `§4.4`, `§6 G4`, and `yang2026_keep_kvcachecentric_memory.md` (`ALFRED` Qwen-2.5-32B `45.50%` SR / `0.635s` TTFT vs CacheBlend `41.37%` / `1.209s`; 14B `44.30%` vs `39.36%`; `2.68x` speedup; `~2.8K` lines on vLLM; one A6000 per model; single-agent scope) all align cleanly with the PDF.
- **`Context Language Models` (`arXiv:2609.37725`)**: `Suffix Cache Reuse` (`35%` less server-side compute than standard SGLang at matched performance) verified in `shao2026_context_language_models.md` and accurately reflected in `§1.2`, `§3.2 K4`, and `§4.2`.
- **Inline tags, roles, and venue normalization**: Verified `[contrast]`/`[non-original]` inline tags across `SURVEY.md` (`LMCache`, `MemAgent 2507.02259`, `Dynamic Cheatsheet`, `MemOS 2505.22101`, `Prompt Cache`, `Mooncake`, `H2O`, `SnapKV`, `ProphetKV`, `2607.08032`), `§0.1`/`§9` consistency on `agent (dialogue-evaluated)`, `180` `| arXiv:` rows + `2` DOI-only entries (`LaMAR`, `PACE`) + `1` namesake (`2607.25915`) matching `182` wiki pages (`180` arXiv + `2` `arxiv: null`? — wait: note in `research-wiki/papers/`, `180` non-null arXiv files + `wei2026_pace_predictive_adaptive.md` + `jiao2026_lamar_latent_multiagent.md` = `182`), and uniform `§0.2`/`§9` venue reporting.
- **`§4.4`, `§6`, `§7` consistency**: `§4.4` Claim 1 and Claim 2, `§6 G1–G12` (except `G9`'s `K6` citation), and `§7.1–§7.6` (`A1–A3`, `B1–B4`, `C1–C3`, `§7.4` taint tracking + strict objects, `E1`, `§7.6`) are mutually consistent with no broken references.

**Remaining Round-2 spot-checks (all 15 verified directly against `research-wiki/papers/*.md` abstracts/enrichments):**
1. **`Mem-α` (`arXiv:2509.25911`) — §2.1, §2.4**: Verified core/episodic/semantic RL memory framework (`wang2025_memα_learning_memory.md`).
2. **`Memp` (`arXiv:2508.06433`) — §2.1, §2.2(a)(c), §2.4**: Verified procedural memory Build/Retrieval/Update/deprecation and transfer from stronger to weaker models (`fang2025_memp_exploring_agent.md`).
3. **`Memory-R1` (`arXiv:2508.19828`) — §2.1, §2.4**: Verified RL over `ADD`/`UPDATE`/`DELETE`/`NOOP` trained on `152` QA pairs (`yan2025_memoryr1_enhancing_large.md`).
4. **`G-Memory` (`arXiv:2506.07398`) — §2.1, §2.4**: Verified three-tier graph hierarchy (insight, query, interaction) for multi-agent systems (`zhang2025_gmemory_tracing_hierarchical.md`).
5. **`LightMem` (`arXiv:2510.18866`) — §2.1, §2.2(c), §2.5.5**: Verified sensory filtering, topic-aware short-term memory, and offline `"sleep-time"` consolidation (`fang2025_lightmem_lightweight_efficient.md`).
6. **`Oblivion` (`arXiv:2604.00131`) — §2.1, §2.2(c)**: Verified uncertainty-gated read path and up to `73%` token-cost reduction at `120K` interaction spans (`rana2026_oblivion_selfadaptive_agentic.md`).
7. **`Contexture` (`arXiv:2611.26980`) — §1.5.3, §4.1, §5 P11**: Verified `64%` of recorded final-history tokens identified as removal candidates via supersession and the exact quote in `§4.1` (`hong2026_contexture_runtime_context.md`).
8. **`Evolving Infra` (`arXiv:2611.12304`) — §3.1, §3.2 K8, §3.4 K8**: Verified P95 TTFT reduction `up to 14x` over NVIDIA Dynamo (`kang2026_evolving_infra_agentadaptive.md`).
9. **`TOPAS` (`arXiv:2608.25523`) — §3.4 K2, §6 G10**: Verified the tradeoff between retaining agent prefix KV and GPU memory available for concurrent batching (`ni2026_topas_workflowaware_prefixstate.md`).
10. **`HiState` (`arXiv:2610.41508`) — §2.4, §2.5.6, §3.2 K1/K8**: Verified SSD recurrent-checkpoint management for hybrid models revisiting earlier prefixes (`pan2026_histate_hierarchical_prefix.md`).
11. **`Bursts That Outlast Themselves` (`arXiv:2611.13412`) — §3.4 K1, §6 G10**: Verified persistent metastable degradation to a `~10%` hit ratio after a burst and prevention via a KV budgeter (`huang2026_bursts_that_outlast.md`).
12. **`Inside the Trap` (`arXiv:2611.08902`) — §3.4 K1, §3.5.4, §6 G10**: Verified burst-induced all-miss trap (`zero hits` to the end in `30/30` runs) and rescue via a session cap (`valse2026_inside_trap_renewal.md`).
13. **`MORTIS` (`arXiv:2611.08638`) — §3.5.1, §4.3 D1**: Verified `"intra-prompt heterogeneity"` and compiler analysis recovering sharing patterns and lifetimes of typed prompt components (`ma2026_mortis_compilerguided_kvcache.md`).
14. **`Nexus` (`arXiv:2608.20397`) — §3.4 K4, §3.5.3, §4.3 D5**: Verified off-anchor RoPE seam drift, depth-adaptive suffix redecode, and `1.1–1.7x` TTFT speedup at moderate depth narrowing to parity at deep context (`arslan2026_nexus_depthadaptive_kvcache.md`).
15. **`LaMAR` (`ASE 2026`, `DOI 10.1145/3832783.3837423`) — §3.2 K5, §9**: Verified multi-agent program-repair KV-cache communication (`jiao2026_lamar_latent_multiagent.md`).

---

### Memory Update

For Round 4/4 (final verification):
- Confirm `§5 P5` no longer says `"KV-form memory exists only outside engines"`, `§4.2` `**M–K**` includes `KEEP` (and `SMem [contrast]`), and `§6 G9` references `§3.2 K5–K6`.
- Confirm `§0.2` lines 22 and 24, `§9` Depth flags (`SMem`, `Bemula`), and `research-wiki/papers/zhou2026_are_ready_agentnative.md` reconcile the `24` vs `25` full-text/enriched count cleanly.

</details>

### Actions Taken
- §5 P5 rewritten: engine-resident KV-form memory exists only for single embodied agents, without deletion or multi-tenant governance (cites 2607.21604, 2507.03724, 2602.23592, 2611.16487).
- §4.2 M–K list now includes KEEP and marks SMem `[contrast]`; G9 points to §3.2 K5–K6.
- Depth accounting corrected. The reviewer read SMem and Bemula as full-text enriched; in fact both were enriched from their stored abstracts (enrichment batch D), so their A depth is correct, and my "25 enriched from full text" was the error. §0.2 now states that 26 core pages have filled analysis sections: 22 from full text and 4 from the abstract (Octopus and HeMeR, whose PDFs I read for specific checks and which are therefore F in §9; Bemula and SMem, which stay A). The agent-native memory study page (2606.24775, F) was enriched from its PDF.

### Status
- Continuing to Round 4 (final round allowed). Difficulty: medium.

## Round 4 (2026-11-28)

### Assessment (Summary)
- Score: 9.5/10 (up from 9)
- Verdict: ready
- Reviewer confirmed all Round-3 fixes. It checked `research-wiki/log.md` and agreed with the executor on the SMem/Bemula depth question. It judged the survey ready as a documents-only deliverable for the brief. Remaining minor, non-blocking items: MemSkill named without an id or reference entry; Octopus/HeMeR wiki pages filled from abstracts although they are F in §9; "(arXiv)" column headers despite DOI-only citations; some leads intentionally not cited (an EMNLP 2026 memory-security survey, SeKV, MemServe, AAFLOW+).

### Reviewer Raw Response

<details>
<summary>Click to expand full reviewer response</summary>

Score: 9.5/10
Verdict: ready

### Confirmation of Round-3 Fixes & Knowledge-Base Audit

All substantive Round-3 issues were fixed directly rather than sidestepped:
- **`§5 P5` contradiction resolved (`SURVEY.md`, line 343):** Now reads `"Memory retrieval is re-encoded on every use; engine-resident KV-form memory exists only for single embodied agents, without deletion or multi-tenant governance"` (citing `2607.21604; 2507.03724; 2602.23592; 2611.16487`), matching `§2.5.2`, `§3.5.1`, `§3.5.6`, `§4.4`, and `§6 G4`.
- **`§4.2` and `§6 G9` alignment (`SURVEY.md`, lines 299, 366):** The `**M–K**` list in `§4.2` now includes `KEEP` and marks `SMem [contrast]`, and `§6 G9` now points to `§3.2 K5–K6, P5`.
- **Agent-native memory study wiki enrichment (`research-wiki/papers/zhou2026_are_ready_agentnative.md`):** Enriched from local PDF text (`9/10` sections populated, logged at `research-wiki/log.md` line 212) and aligns cleanly with `SURVEY.md §2.3` (`12 systems and two baselines`, `5 workloads / 11 datasets`, `localized maintenance` vs global reorganization, no KV/serving-engine evaluation).
- **Depth-count & abstract-fallback disagreement resolved (`SURVEY.md` lines 22, 24; `research-wiki/log.md` lines 110–132, 209–212):** Checking `research-wiki/log.md` directly confirms **the executor was right on `SMem` (`2609.32395`) and `Bemula` (`2610.18052`)**. Both `wang2026_memory_cache_exact.md` and `xie2026_can_agents_forget.md` were filled via `page-abstract-fallback` (`log.md` lines 130–131) rather than full-text PDF extraction (both files explicitly mark out-of-abstract checks as `(not evaluated in abstract)`). Across the wiki, `22` pages are enriched from `local-pdf-text` and `4` from `page-abstract-fallback` (`Octopus`, `HeMeR`, `Bemula`, `SMem`) = `26` filled pages; `SURVEY.md` line 24 now documents this split accurately alongside the `24` **F**-marked entries in `§9` (`22` full-text-enriched pages plus `Octopus` and `HeMeR`, whose PDFs were inspected by the author).

---

### Whole-Document Judgment Against `RESEARCH_BRIEF.md`

As a documents-only deliverable for `RESEARCH_BRIEF.md`, `SURVEY.md` is **ready**:
- **Requirements & structural compliance:** All three modules follow the exact five-dimension template (`§1.1–§1.5`, `§2.1–§2.5`, `§3.1–§3.5`), cover every requested sub-topic (context operations and five pain points; five memory types, five innovations, and the memory–KV disconnect; six KV techniques, four verified named systems `Penelope`, `KVTether`, `AgentKVShift`, and `Cache Engineering/AKV`, and six KV shortcomings), and preserve honest negative/thin flags (`§1.5.3` tool-return semantic contamination marked `thin`; `§3.2 K6` semantic KV reuse marked absent at the KV level).
- **Scope & citation hygiene:** Temporal scope (`2023–2026`), agent-vs-chat/RAG boundaries (`§0.1`), `[contrast]`/`[non-original]` inline tags, `agent (dialogue-evaluated)` tagging, and uniform `§0.2`/`§9` venue rules are cleanly enforced across `181` cited papers (`179` arXiv + `2` DOI-only `PACE` and `LaMAR`) plus `1` disambiguating namesake (`arXiv:2607.25915`), backed 1-to-1 by `182` wiki pages.
- **Cross-cutting synthesis & framework entry points:** `§4` establishes the five coupling channels, full-text checks of closest three-layer candidates, `D1–D6`, and a narrowly bounded, two-part falsifiable integration claim (`§4.4`) positioned against `2607.08032`. `§5` (`P1–P12`), `§6` (`G1–G12`), and `§7` (`A1–A3`, `B1–B4`, `C1–C3`, `§7.4`'s taint-tracking vs strict-object resolution, `E1`'s joint `(W, B_KV, B_M)` benchmark, and `§7.6`) provide a coherent, evidence-backed blueprint for a jointly governed framework.

---

### Remaining Minor Weaknesses (Recorded, Non-Blocking)

1. **Dangling unindexed mention of `MemSkill` (`SURVEY.md`, line 185)**
   - *Issue*: `§2.4` (row `Learned memory operations`, line 185) names `MemSkill` alongside `Memory-R1, Mem-α, AgeMem`. `MemSkill` (`arXiv:2602.02474`) was extracted in `notes/m2_memory.md` (line 33) but has neither a `§9` entry nor a page in `research-wiki/papers/` (`182` wiki pages vs `181` cited entries).
   - *MINIMUM fix*: Either drop `MemSkill` from line 185's parenthetical or add `arXiv:2602.02474` to `§9` and `research-wiki/papers/` (updating the `§0.2` count to `183`).

2. **Minor wiki-vs-`§9` depth mismatch on `Octopus` and `HeMeR` (`research-wiki/log.md` lines 128–129, 132)**
   - *Issue*: While `§0.2` line 24 transparently explains the discrepancy, `Octopus` (`sha2026_octopus_one_brain.md`) and `HeMeR` (`chun2026_hemer_heterogeneous_memory.md`) are marked **F** in `§9` yet still carry `page-abstract-fallback` summaries in the wiki rather than full-PDF enrichments; conversely, `research-wiki/log.md` line 132 records a post-full-text thesis check on `SMem` (`wang2026_memory_cache_exact.md`) while `SMem` stays **A** in `§9` (its cited claims in `SURVEY.md` are all in the abstract).
   - *MINIMUM fix*: Optional future cleanup—run `wiki-enrich` from local PDF text on `Octopus` and `HeMeR` so all **F** entries are full-text-backed in `research-wiki/papers/` as well.

3. **Minor table column header wording and remaining excluded DOI-only works**
   - *Issue*: Table headers in `§1.2`, `§2.2(a)`, `§2.2(c)`, `§3.2`, and `§5` label the citation column `(arXiv)` even though `§1.2 C6` cites `AgentDiet (FSE 2026)` and `§3.2 K5` cites `LaMAR (ASE 2026, DOI 10.1145/3832783.3837423)`. Separately, the excluded non-arXiv survey (`EMNLP 2026`, `doi:10.18653/2026.emnlp-main.2296`) and skipped arXiv leads (`SeKV 2606.31145`, `MemServe 2406.17565`, `AAFLOW+ 2607.10987`) remain outside the `181` cited items per the author's stated scope/prioritization.
   - *MINIMUM fix*: Optionally change `(arXiv)` column headers to `(ID)` or `(arXiv / DOI)`.

---

### Claims Verified as Correct

- `SURVEY.md §5 P5` (line 343), `§4.2` `**M–K**` (line 299), and `§6 G9` (line 366) verified consistent with `§2.5.2`, `§3.2`, `§3.5`, and `§4.4`.
- `SURVEY.md §0.2` counts (`181` cited = `179` arXiv + `2` DOI-only; `1` namesake `2607.25915`; `182` wiki pages; `24` **F** rows; `26` filled wiki pages = `22` `local-pdf-text` + `4` `page-abstract-fallback`) verified line-for-line against `§9` and `research-wiki/log.md`.
- `research-wiki/papers/zhou2026_are_ready_agentnative.md` verified enriched (`9/10` sections filled from PDF) and aligned with `SURVEY.md §2.3`.
- Cross-check of `SURVEY.md` against `RESEARCH_BRIEF.md` verified complete coverage of all brief requirements, constraints, modules, dimensions, named systems, pain points, gaps, and innovation entry points.

---

### Memory Update

Review cycle complete (Round 4/4, `ready`). Only optional post-review housekeeping remains (`MemSkill` on line 185, `(arXiv / DOI)` table headers, and optional PDF wiki enrichment of `Octopus`/`HeMeR`).

</details>

### Actions Taken (post-review housekeeping, not re-scored)
- MemSkill cited with its id (2602.02474) in §2.4, added to §9 and ingested in the wiki (183 pages; §0.2 updated to 182 cited = 180 arXiv + 2 DOI-only, plus the namesake).
- Citation column headers changed to "(arXiv / DOI)".
- Not done: re-enriching the Octopus and HeMeR wiki pages from full text (optional; §0.2 states the split). The uncited leads stay out by the scope rules in §0.1.

### Status
- Stopping: maximum of 4 rounds reached. The score rose every round (7 → 8 → 9 → 9.5), and the final verdict is "ready".

## Final Summary

| Round | Score | Verdict |
|---|---|---|
| 1 | 7/10 | almost |
| 2 | 8/10 | almost |
| 3 | 9/10 | almost |
| 4 | 9.5/10 | ready |

Remaining objections at the end, all minor: the Octopus/HeMeR wiki pages are filled from abstracts (optional re-enrichment); some reviewer leads are deliberately not cited (a non-original EMNLP 2026 memory-security survey; SeKV and MemServe as general non-agent KV work; AAFLOW+). Evidence gaps that the survey itself flags as thin, and which no fix can close without new papers: semantic contamination from tool returns, semantic (token-different) KV reuse, and measured cross-layer consistency.

## Method Description

The deliverable is a literature survey, not a system. Four ARIS `/research-lit` runs (context, memory, KV cache, cross-cutting) searched the arXiv API, OpenAlex and the web; Semantic Scholar was rate-limited throughout. Every candidate passed `verify_papers.py`. Read-only fan-out workers extracted abstract-level fields, and the author read full text for the core papers. Each cited paper has a page in `research-wiki/`; 26 core pages are enriched (22 from full text), and gaps G1–G12 are linked by `addresses_gap` edges. `SURVEY.md` is organized as three modules × five dimensions, a cross-cutting coupling analysis with a two-part scoped integration claim, pain points P1–P12, gaps G1–G12 and entry points A1–A3, B1–B4, C1–C3 and E1. Numbers were checked mechanically against stored abstracts and PDF text, and the survey was reviewed for four rounds by a Gemini reviewer over the Cursor bridge.

Termination notes: `/result-to-claim` was not run, because this documents-only project has no experiment results to convert, so no `CLAIMS_FROM_RESULTS.md` exists. `/render-html` was skipped (non-blocking convenience step).
