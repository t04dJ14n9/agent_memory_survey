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
