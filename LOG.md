# LOG — agent_memory_survey

Dated log of each stage, newest last.

## 2026-11-28 — Stage 1: wiki init and seeding

- `/research-wiki init` created `research-wiki/` (helper `.aris/tools/research_wiki.py`).
- Network note: the CVM's `https_proxy` is an `https://` proxy, which Python 3.11 `urllib` cannot tunnel through (`http.client.BadStatusLine`). Direct access to `export.arxiv.org` works, so wiki-helper calls run with the proxy variables unset (`env -u https_proxy ...`). curl through the proxy also works.
- Seeded 10 in-scope papers from sibling tracks (read-only; no sibling files edited). Each was re-fetched from the arXiv API, which confirmed the id and title:
  - from `native_memory`: LiveMem 2608.02515, Can Agents Forget (Bemula) 2610.18052, RPMem 2609.23466, Metis 2607.26760, MemT-1.0 2610.26825, SMem "Memory as a cache" 2609.32395, auditable deletion (Ramesh) 2607.27539, User as Engram 2606.19172;
  - from `engram_serving`: aLoRA cross-model KV reuse for multi-turn adapter pipelines 2512.17910, CacheBlend 2405.16444 (kept as the RAG contrast case).
- Left out as general inference with no Agent angle (brief Non-Goals): Marconi, Tail-Replay, SuffixReplay, POP, SPEED, SwiftKV, YOCO, and the parametric-memory-layer / unlearning-benchmark papers (memory layers, WMDP, TOFU, MUSE, NPO, etc.).
