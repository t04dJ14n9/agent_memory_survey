# LOG — agent_memory_survey

Dated log of each stage, newest last.

## 2026-11-28 — Stage 1: wiki init and seeding

- `/research-wiki init` created `research-wiki/` (helper `.aris/tools/research_wiki.py`).
- Network note: the CVM's `https_proxy` is an `https://` proxy, which Python 3.11 `urllib` cannot tunnel through (`http.client.BadStatusLine`). Direct access to `export.arxiv.org` works, so wiki-helper calls run with the proxy variables unset (`env -u https_proxy ...`). curl through the proxy also works.
- Seeded 10 in-scope papers from sibling tracks (read-only; no sibling files edited). Each was re-fetched from the arXiv API, which confirmed the id and title:
  - from `native_memory`: LiveMem 2608.02515, Can Agents Forget (Bemula) 2610.18052, RPMem 2609.23466, Metis 2607.26760, MemT-1.0 2610.26825, SMem "Memory as a cache" 2609.32395, auditable deletion (Ramesh) 2607.27539, User as Engram 2606.19172;
  - from `engram_serving`: aLoRA cross-model KV reuse for multi-turn adapter pipelines 2512.17910, CacheBlend 2405.16444 (kept as the RAG contrast case).
- Left out as general inference with no Agent angle (brief Non-Goals): Marconi, Tail-Replay, SuffixReplay, POP, SPEED, SwiftKV, YOCO, and the parametric-memory-layer / unlearning-benchmark papers (memory layers, WMDP, TOFU, MUSE, NPO, etc.).

## 2026-11-28 — Reviewer bridge test and source check

- Cursor bridge test call (`mcp__cursor__cursor`, model `gemini-4-hydrogen-xhigh`, cwd = this folder): succeeded; it reported model "Gemini 4 Hydrogen 300K Extra High" and answered the probe correctly.
- Source reachability (proxy unset): arXiv API and arXiv PDFs answer (200); OpenAlex answers (200, keyless shared budget); Semantic Scholar API returns 429 (rate-limited) with and without the proxy. A 429 is "source unavailable", not "no results".

## 2026-11-28 — Named-system verification (arXiv API, abstracts fetched)

Queries run on the arXiv API (hits in brackets): `all:KVTether` [1], `all:"KV Tether"` [0], `all:"KV-Tether"` [0], `all:AgentKVShift` [1], `all:KVShift` [0], `all:"KV Shift" AND all:agent` [0], `ti:Penelope` [8, one 2026 ML paper on latent reasoning, the rest physics], `all:Penelope AND all:cache` [1], `all:Penelope AND all:agent` [5], `ti:"cache engineering"` [2], `all:"cache engineering" AND all:agent` [4].

| Named system | Verdict | Paper |
|---|---|---|
| Penelope | Found | arXiv:2611.00391, "Rethinking KV Cache Eviction for Agentic LLM Serving" (Fan et al., 2026-10-30); the system built in SGLang is named Penelope. Not to be confused with arXiv:2607.25915 "Penelope: Localized Latent Recurrence for Efficient Structured Reasoning", which is latent reasoning, not KV cache. |
| KVTether | Found | arXiv:2609.39819, "Capture the lifecycle: KV Cache management in ReAct Agents with KVTether" (Fu et al., 2026-09-30). |
| AgentKVShift | Found | arXiv:2607.21604, "AgentKVShift: Efficient KV Cache Reuse for Agentic Memory Systems" (Pandey et al.; the API lists published 2026-05-15 for a 2607 id, an inconsistency noted but not resolved). |
| Cache Engineering | Found | arXiv:2610.28577, "Cache Engineering for Agents" (Fu, Wang et al., 2026-10-20); proposes the cache-engineering scheme and the AKV serving engine. |

Also surfaced: PACE arXiv:2611.10240 (plan-aware KV retention plus bounded positions for long-horizon agents).

## 2026-11-28 — Stage 2a: `/research-lit` Module 1 (Agent context management)

- Sources that answered: arXiv API (19 queries via `arxiv_fetch.py`), OpenAlex (4 queries), WebSearch (3 queries). Semantic Scholar: HTTP 429, contributed nothing. Local library: empty (WARN).
- 45 candidates, all verified by `verify_papers.py` (PASS, 45/45 via arXiv). Extraction: 8 read-only `aris-fanout-leaf` shards on abstracts; shard 8 did not return after a session restart and was processed by the one allowed sequential fallback. Coverage 45/45. Notes: `notes/m1_context.md`.
- PDFs read in part (downloaded to `literature/pdfs/`, now git-ignored): MemGPT 2310.08560, Complexity Trap 2508.21433, ACON 2510.00615, Context-Folding 2510.11967, Don't Break the Cache 2601.06007.
- Wiki: ingested 16 Module 1 papers (titles checked against the intended ids). Wiki total 26.

## 2026-11-28 — Stage 2b: `/research-lit` Module 2 (Agent memory management)

- Sources that answered: arXiv API (36 queries), OpenAlex (4 queries), WebSearch (2 queries), local PDFs (MemGPT). Semantic Scholar: HTTP 429 again.
- 53 candidates (46 new plus 7 seeded `native_memory` papers), all verified (PASS, 53/53 via arXiv). 8 leaf shards (haiku), all returned; coverage 53/53. Notes: `notes/m2_memory.md`.
- PDFs read in part: MemOS 2507.03724 (activation memory = KV cache, cross-type migration, §6.5 KV-injection study run in HF transformers with memory pre-cached on GPU), AgeMem 2601.01885 (memory tool table), Mem0 2504.19413, A-MEM 2502.12110, agent-native memory study 2606.24775.
- Main counterexample to an "unintegrated" thesis: MemOS treats KV cache as a memory type with lifecycle and migration. The survey must scope the integration claim around it (no serving-engine prefix-cache integration, no agent-side context editing in its KV path).
- Wiki: ingested 28 Module 2 papers (titles checked). Wiki total 54.
- Module 3 notes started (`notes/m3_kv.md`) from the four named-system PDFs.

## 2026-11-28 — Stage 2c: `/research-lit` Module 3 (Agent-specific KV-cache reuse)

- Sources that answered: arXiv API (30 queries), OpenAlex (3 queries), WebSearch (1 query), local PDFs (KVTether, Penelope, Cache Engineering, AgentKVShift, Don't Break the Cache). Semantic Scholar: HTTP 429 again (unavailable all day).
- 50 candidates, all verified (PASS, 50/50 via arXiv). 8 leaf shards (haiku), all returned; coverage 50/50. Notes: `notes/m3_kv.md`.
- PDFs read in part: the four named systems plus Continuum 2511.02230.
- Finding that reshapes the cross-cutting section: by late 2026 there is active harness↔engine co-design for context↔KV (KVTether, Cache Engineering/AKV, Leyline, HEAR, Contexture, CacheScout, plus Self-GC and ReFold on the context side). The integration claim must be scoped to what these leave out: long-term/cross-session memory as a participant, and one lifecycle/consistency model across all three layers.
- Wiki: ingested 35 Module 3 papers (titles checked). Wiki total 89.

## 2026-11-28 — Stage 2d: `/research-lit` cross-cutting (context × memory × KV coupling)

- Sources that answered: arXiv API (12 queries), OpenAlex (3), WebSearch (2), local PDFs. Semantic Scholar: 429.
- 24 candidates, all verified (PASS). 4 leaf shards on sonnet (layer-coupling reading needs judgment), coverage 24/24. Notes: `notes/x_cross.md`.
- PDFs downloaded: "Aborted but Not Forgotten" 2608.15939, "Letting Models Manage Their Own Context" 2611.34147, HEAR 2610.06597, Leyline 2606.01065, Contexture 2611.26980.
- Result: pairwise couplings are common (C–K most), and three-layer systems exist but are partial (Octopus: in-episode recurrent memory under RL; AgentInfer: no stated memory/context→KV link; MemOS: KV as activation memory outside a shared serving engine; HeMeR: memory→KV reconciliation for embodied agents). No located paper gives one lifecycle/consistency model spanning harness context edits, long-term memory writes/deletion and engine KV. The survey states the absence claim with this scope.
- Wiki: ingested 16 cross-cutting papers. Wiki total 105.

## 2026-11-28 — Stage 2e: `/wiki-enrich` on 22 core pages

- Enriched 22 pages the survey relies on (named systems, MemOS, AgeMem, Octopus, HeMeR, rollback consistency, HEAR, Leyline, Contexture, Continuum, ACON, Complexity Trap, Context-Folding, Don't Break the Cache, MemGPT, Mem0, A-MEM, Bemula, SMem). Four sonnet workers filled the 9 TODO sections per page; 18 pages from local PDF text, 4 from the stored abstract. Provenance logged per page in `research-wiki/log.md`; query pack rebuilt.
- Audit: diff touches exactly the 22 pages; frontmatter, Connections and Abstract untouched; no TODO markers left; spot-checked numbers (MemOS 45.27/50.18, 91.4%; Don't Break the Cache 6.1–30.9%; KVTether 16.5%/12.4%) against PDF text.
- Corrections from full-text checks: KVTether states are Active/Suspended/Discarded and its 26.3%/17.4% are "up to" (averages 16.5%/12.4%); Continuum's ">8x" is one real SWE-agent run (emulated 1.12–3.66x); Don't Break the Cache's "13–31% TTFT" abstract figure differs from its own tables (6.1–30.9%, one −2.9% case); SMem composes at fixed block indices; HEAR uses Mooncake only as an evaluation trace; Octopus reclaims KV at episode end (cross-episode memory is future work); HeMeR leaves concurrent multi-agent memory/KV consistency open. Notes and two wiki theses corrected.

## 2026-11-28 — Stage 3: SURVEY.md written

- Advisor review before writing led to: full-text checks of Octopus, HeMeR, AgentInfer (downloaded), HEAR, Leyline, Contexture, MemOS for "described vs evaluated" coupling; correction of the HEAR/Mooncake note; venue rule (arXiv comment, proceedings DOI or venue page only); recovery of venue papers DualPath (SIGCOMM 2026; arXiv 2602.21548), PACE (ACL 2026, DOI only), LEGOMem (AAMAS 2026; arXiv 2510.04851), Q-KVComm (2512.17914).
- `SURVEY.md` (~15.6k words): §0 scope/method/named systems/traceability to the brief; §1–§3 modules × five dimensions; §4 cross-cutting coupling model, full-text coupling table, shared deficiencies D1–D6, scoped integration claim; §5 pain points P1–P12; §6 gaps G1–G12; §7 innovation entry points (architecture A1–A3, memory B1–B4, cache C1–C4, evaluation E1); §8 conclusion; §9 generated reference table (163 arXiv papers + 1 DOI-only; depth F for 23, A otherwise; venue only from primary sources; contrast/non-original roles).
- Gate checks: every cited arXiv id has a wiki page (58 backfilled with `sync`; wiki now 167); a mechanical number check matches every number on each citing line against that paper's stored abstract/PDF text (remaining 3 hits are section numbers and the DOI-only PACE, verified by hand); PACE name collision disambiguated.
- Wiki graph: `gap_map.md` mirrors G1–G12; 17 evidenced `addresses_gap` edges added.

## 2026-11-28 — Stage 4: review loop, Round 1

- Bridge re-tested immediately before Round 1: OK. Round 1 sent on a new Cursor thread (`ab26bc4a…`), reviewer reported "Gemini 4 Hydrogen 300K Extra High".
- **Round 1 score: 7/10, verdict "almost".** Main objections: AgentInfer mischaracterized (its AgentCompress pre-computes KV for compacted context); Plans Fade Fast results conflated; missing works (CLM, KEEP, AgentDiet, RLM, DPPM, SeKV, MemoryDojo, TrustMem, U-Fold, Cache-to-Cache, LaMAR, named baselines); HeMeR also runs on HF Transformers; role tags (conversational memory systems, general serving papers) and the non-original rule in D6; Module 2 has six subsections instead of five; taxonomy axis overlaps; §4.4 too brittle; §7 design tension (approximate suffix reuse vs strict deletion), orphan G11, B2/C4/E1 under-specified; venue labels inconsistent with PDFs; MemAgent short-name clash; page-count mismatch.
- Raw response: `review-stage/ROUND_1_RESPONSE.md` and `review-stage/REVIEWER_MEMORY.md`.

## 2026-11-28 — Stage 4: review loop, Round 2

- Round 1 fixes committed (`c230327`): AgentInfer/KEEP/HeMeR coupling corrected; Plans Fade Fast reworded; Module 2 restructured to five dimensions; §4.4 split into two claims; §7.4 design rule (approximate reuse vs strict deletion); roles, venues and references reconciled; 14 reviewer-suggested papers verified on arXiv and added. While fixing, I found KEEP runs inside vLLM and corrected my own claim.
- **Round 2 score: 8/10, verdict "almost"** (up from 7). Remaining: propagate KEEP and CLM's Suffix Cache Reuse to §3.5/§4.2/G4; inline role tags (LMCache, MemAgent long-context, Dynamic Cheatsheet, MemOS vision) and dialogue-role wording; one venue rule in §0.2 and §9 with consistent OpenAlex handling; KEEP single-request scope; optional DOI-only papers.

## 2026-11-28 — Stage 4: review loop, Rounds 3–4 and close

- Round 2 fixes committed (`21ea094`). **Round 3: 9/10, "almost"** (stale P5 statement, M–K list, G9 pointer, depth accounting). Fixes committed (`7062681`, `572878e`); during this round the reviewer's SMem/Bemula depth reading was disputed with evidence from `research-wiki/log.md`, and the reviewer agreed in Round 4.
- **Round 4 (final): 9.5/10, verdict "ready".** The loop stopped at the 4-round maximum. Scores: 7 → 8 → 9 → 9.5.
- Post-review housekeeping (not re-scored): MemSkill id and reference; "(arXiv / DOI)" column headers; wiki 183 pages.
- Remaining minor objections: the Octopus/HeMeR wiki pages are abstract-filled; some leads are deliberately uncited (non-original security survey, general KV work SeKV/MemServe, AAFLOW+).
- Review record: `review-stage/AUTO_REVIEW.md` (all raw responses), `review-stage/REVIEWER_MEMORY.md`, `review-stage/REVIEW_STATE.json` (status completed).

## 2026-11-28 — Final checks after review

- `verify_papers.py` run on the 18 cited arXiv papers added after the module runs (recovered venue papers, reviewer leads, namesake): PASS, 18/18. §0.2 reworded so that the verification and extraction claims match what was done.
- Audited the four later wiki enrichments (AgentInfer, 2611.34147, KEEP, agent-native memory study): no frontmatter, Connections or Abstract changes; no TODO markers left.
- §0.4 gained a row for the brief's Module 3 operations; "cross-task migration" is marked thin (no located agent work).
- `notes/x_cross.md` got a dated correction (AgentInfer compression→KV link; KEEP row; HeMeR substrate; CLM Suffix Cache Reuse).
- Review tracing: `save_trace.sh` was not run (the Cursor bridge is not one of the skill's traced backends). The verbatim reviewer responses are `review-stage/ROUND_{1..4}_RESPONSE.md`, also embedded in `review-stage/AUTO_REVIEW.md` and `review-stage/REVIEWER_MEMORY.md`.
- The final review score (9.5/10, "ready") applies to commit `572878e`. The MemSkill id/reference, "(arXiv / DOI)" headers and these final-check edits came after it and were not re-reviewed.
- Housekeeping note: downloaded PDFs are local and git-ignored. `.aris/survey-run.jsonl` (this run's stream log, untracked) contains the proxy credential in clear text from an early environment check; it was never committed.

## 2026-11-29 — Full-text audit of abstract-only papers; Octopus/HeMeR wiki pages

- Prompted by a note that only 24 of 181 references were read in full: read the full text of the 16 abstract-only papers the cross-cutting claims lean on most (Claim 2's closest set; the M–K list; C–K systems at serving scale; D1/D2 evidence). Four sonnet workers, six neutral questions per paper with verbatim quotes; I re-checked the quotes behind every edit against the extracted text (`grep -a`; two extracts contain NUL bytes).
- Result: none falsifies Claim 1 or Claim 2. One outright error fixed (Bemula cited as K→M evidence, though it measures no KV). Near-misses now named in §4.4 (Evolving Infra for Claim 1, SMem for Claim 2). D2 and D4 reworded; about 20 qualifications across §1.4, §2.1, §2.4–2.5, §3.2–3.5, §4, §5, §7; two single-author citations fixed (PACE, AMV-L); MSA → `[contrast]`, BIO-MEMART → dialogue-evaluated. Depth F now 40 of 181.
- Octopus and HeMeR wiki pages re-filled from full text (forced, 9/9 sections); Octopus's relevance line no longer overstates it as joint governance. Query pack rebuilt.
- Reports: `review-stage/fulltext-audit-2026-11-29/`. Correction appended to `notes/x_cross.md`.
- Not done: the reviewer re-round on `572878e..HEAD`. The call to the Cursor bridge from Bash was blocked by the session's permission classifier; it needs the user's approval or a session started in this folder with the bridge loaded. The 9.5/10 score applies to `572878e`, not to these edits.
- Follow-up checks before close (same day): re-verified with `grep -a` every number and quote the audit edits added (all supported; corrected CWL "caps eviction frequency" → caps its token budget, Evolving Infra 14x → 13.92x on replayed Claude Code traces, Self-GC quote). Grep confirms Evolving Infra has no memory store and SMem no cross-session store. Added an Evolving Infra row to the §4.2 table, tagged MSA `[contrast]` in the M–K list, labelled CLM as C→K in P6, qualified MemT-1.0 in §2.2. §0.2 now names the 15 §4 papers still read only by abstract and the two statements that rest on abstracts (D6; the C–M "no KV" reading). Wiki diff checked: frontmatter, headings and abstracts of the two re-enriched pages untouched.
- Vault: pointer only, in `Auto-Research-Workspace.md` (table row + 2026-11-29 state), via one claude-obsidian save transaction (`save-20261129-agent-memory-survey-pointer`); strict lint and markdownlint clean; not committed in the vault. Workspace `RESEARCH_STATUS.md` has a new 2026-11-29 section.

## 2026-11-29 — Full-text audit, second pass (remaining 15 §4 papers)

- Read in full the 15 papers §4 still cited from abstracts (four sonnet workers, same six-question protocol; I re-checked the quotes behind each edit with `grep -a`). None falsifies Claim 1 or Claim 2. Depth F is now 55 of 181; every paper §4 cites by id is F.
- Corrections: Penelope's TraceLab-data statistics had been credited to the TraceLab paper (§3.3.1); TraceLab moved from "low reuse" evidence to "high but costly misses" (P4, P10); Beyond Token Savings no longer cited as cache-state evidence (its Qwen runs had prefix caching off) in §1.1, §1.5, §4.1, D6, P1; Plans Fade Fast's 22.0% described as a recency-only window and as descriptive (§1.4, §1.5, D4, P8); 2610.07782's heading changed to "cost visible, benefit not"; D4 and D5 wording (rate–distortion survey, EPIC, Nexus); Positioning names the rate–distortion three-tier sketch and 2610.07782's three tiers; HeMeR's MemRL baseline noted as a reimplementation; StateLM's notebook noted as episode-scoped; four venues and one author corrected.
- Reports: `review-stage/fulltext-audit-2026-11-29/w5.md`–`w8.md`; correction appended to `notes/x_cross.md`.
