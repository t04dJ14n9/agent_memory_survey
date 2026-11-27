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
