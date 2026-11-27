---
type: paper
node_id: paper:zhang2026_aborted_but_not
title: "Aborted but Not Forgotten: KV-Cache Retention Breaks Rollback Consistency in Language Agents"
authors: ["Guijia Zhang", "Harry Yang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2608.15939"
  doi: null
  s2: null
tags: ["cross-cutting", "c-k", "consistency", "rollback"]
added: 2026-11-27T16:52:27Z
---

# Aborted but Not Forgotten: KV-Cache Retention Breaks Rollback Consistency in Language Agents

## One-line thesis
Shows KV retained by the serving session breaks rollback consistency: a transcript-level abort leaves stale attended state that flips protected effects in 25 of 63 audited cells; transaction-local cache restoration fixes it.

## Problem / Gap
Agent runtimes assume a rejected branch is taken back by dropping it from the application transcript, but a serving session that retains KV across the abort keeps attending to the rejected content. The paper's claim is a cross-layer rollback-consistency contract between the application's logical rollback and the model's attended state, whose violation can stay invisible to the application.

## Method
A same-token / different-cache audit holds decision-step tokens identical across a stale arm (retained KV encoding the aborted branch) and a fresh arm (KV rebuilt from committed state), so any effect difference is attributable to the cache alone. The fix is a transaction-local cache restore, realized by rebuilding from the committed transcript, truncating the stale KV (DynamicCache.crop), or restoring a pre-abort checkpoint. The two-layer property separates attended-state rollback integrity from effect-level rollback consistency.

## Key Results
- Seven open-weight families (3.8B-36B), 63 paired attack cells on HuggingFace transformers DynamicCache: retained KV alone flips a typed protected effect in 25/63 cells, the attacker token is absent from the served request in 63/63, and fresh-cache rebuild or full cold restart closes every cell (0/63).
- LangGraph time-travel abort: verified logical rollback still leaves KV stale, 25/45 cells across five families; wiring the restore into the abort handler gives 0/45. A prompt-level "distrust rejected content" guard only reduces flips from 25/45 to 14/45.
- Cost model (prefill t(n) = 16.17 + 0.0127 n ms): transaction-local restore vs global flush is 101 vs 6,481 ms (1 vs 64 tenants) in multi-tenant shared-KV serving and 2,301 vs 73,620 ms (1 vs 32 tenants) in stateful agent sessions; tie at 1,620 ms in a single 128k-context session.

## Assumptions
- The channel needs a retained session/KV handle (stateful sessions, continued-generation APIs, agent-memory caches); content-addressed automatic prefix caches such as vLLM's reuse only prefixes present in the request and are exempt.
- Greedy decoding (temperature 0) on a 7 x 3 x 3 grid of models, injection vehicles and residue strengths; harm measured by an instrumented effect executor delivering to a recipient outside the allowlist.
- Verified on HuggingFace transformers and an end-to-end session app; provider-hidden caches recorded as UNKNOWN.

## Limitations / Failure Modes
- Paper lists as future work: a full multi-model stochastic rate study, RBAC/human-in-the-loop policies, hybrid-Mamba and Mistral caches, structured defenses (provenance, branch-scoped KV, capability gating), and a cross-engine rewind-vs-re-prefill benchmark.
- Cost numbers are single-engine extrapolations, linear in prompt length as a conservative lower bound; susceptibility varies by model (9/9 to 0/9) and is not monotonic in size.
- vLLM and SGLang throughput serving layers are content-addressed and not shown vulnerable; no restore path is implemented inside a production serving engine (not evaluated).

## Reusable Ingredients
- Same-token / different-cache paired audit with per-cell checks that the carrier token is absent from the fed tokens.
- Three transaction-local restore primitives (re-prefill committed prefix, crop to committed length, checkpoint restore) that touch only the aborted session.
- Two-layer rollback-consistency property (attended-state integrity vs effect-level consistency) as a test specification for any context-edit feature.

## Open Questions
- Can branch-scoped KV or provenance tags remove stale residue without re-prefilling the whole prefix?
- How do rollback-consistent restores compose with span-level cache edits such as in-place splices?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Supplies the correctness requirement for a joint framework: any context or memory rollback must restore the attended KV state, not just the transcript. It is the main evidence for a context-memory-cache consistency contract in the gap table.

## Abstract (original)

> Stateful language agents assume a rejected branch can be taken back by clearing it from the application transcript. We show this breaks when the serving session retains key/value (KV) state across the logical abort: the model can continue attending to content the application believes it discarded. We formalize the missing guarantee as rollback consistency: a complete abort must restore the state the model attends, not just the transcript. The key failure is cross-layer: a correct logical rollback need not compose with retained inference state, and the gap can remain invisible to the application. To isolate cache effects from text effects, we introduce a same-token/different-cache audit that holds decision-step tokens identical while varying only whether the cached prefix is stale or rebuilt from committed state. Across seven open-weight families (3.8B-36B), retained KV alone flips a typed protected effect in 25 of 63 audited cells, while attacker tokens are absent from the served request in all 63; rebuilding the cache closes every cell. The channel reproduces in an end-to-end session application, on the default Hugging Face Transformers cache-reuse path, and under LangGraph time-travel, where verified logical rollback can still leave attended KV stale. Susceptibility varies across models, but the underlying attended-state integrity violation is structural. We rule out position and length confounds, generalize across protected effects, policy structures, and a cache-isolated Mixture-of-Experts model, and show that transaction-local cache restoration closes the channel without requiring a global cache flush. All headline results are deterministic and reproducible from released artifacts.

