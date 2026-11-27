---
type: paper
node_id: paper:ma2026_leyline_cache_directives
title: "Leyline: KV Cache Directives for Agentic Inference"
authors: ["Bole Ma", "Jan Eitzinger", "Harald Koestler"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2606.01065"
  doi: null
  s2: null
tags: ["m3-kv", "m1-context", "kv-directives", "cross-cutting"]
added: 2026-11-27T16:45:47Z
---

# Leyline: KV Cache Directives for Agentic Inference

## One-line thesis
Leyline adds serving-side KV directives so a harness can splice out or replace cached spans without re-prefilling the suffix, with closed-form RoPE correction.

## Problem / Gap
Agentic LLMs edit their conversations (retry failed tool calls, drop stale outputs), but no serving primitive lets a policy remove or replace a cached span and continue without re-prefilling everything after it. Production harnesses re-prefill on every edit, and kernel-level eviction methods cannot accept policy directives from outside the kernel.

## Method
A declarative (span, replacement) directive 4-tuple separates what to edit from how to preserve position correctness, with a declared mode: in-place splice or prefix-trimmed re-prefill for semantic forgetting. An architecture-agnostic interface routes to a per-architecture kernel that applies a closed-form delta-rotation (RoPE closure) correction to downstream cached positions, integrated with the SGLang radix prefix cache so the unchanged prefix subtree survives the edit. The rotation kernel is borrowed from Ma et al. (2026, Irminsul); the directive layer is the new contribution.

## Key Results
- Three-arm message-edit microbenchmark on live SGLang (DeepSeek-V2-Lite, about 17K-token prompts): replay cache-hit rate radix 49.6% vs Leyline splice 60.8% (+11.2 pp at C in {1, 4, 8, 16}); end-to-end latency win peaks at -241 ms (-4.4%) at C=8.
- debug-gym (8 mini_nightmare tasks x 4 seeds, JoyAI-LLM Flash, standard re-prefill arm): a ten-line truncation policy lifts solve rate from 10/32 = 31.2% to 15/33 = 45.5%, +14.3 pp.

## Assumptions
- Kernel is MLA-specific (rotation on the 64-dim Kpe slice); extension to GQA/MHA is sketched, with a boundary-token recomputation pass as the next step.
- Edits are aligned to chat-message boundaries in the policy-derived runs; mid-message splices show high model-side sensitivity on JoyAI and GLM.
- Serving engine is SGLang with radix cache; a policy outside the kernel decides what to edit.

## Limitations / Failure Modes
- Paper admits the two validation legs are not composed: the mechanism leg uses synthetic prompts and the policy leg runs debug-gym under the standard re-prefill arm, so the composed splice-plus-policy ablation is not run.
- Workload coverage is 8 debug-gym tasks x 4 seeds at a single truncation threshold on one model; no SWE-bench, web-research or longer-horizon workloads. Drift under thousands of re-rotations of one slot is not measured (100 chained bf16 rotations give 2.6x10^-2 rel-L2).
- On live GQA models the rotation acts on dimensions that also carry content, so sensitivity to ill-formed cache state is stronger than on MLA (paper's App. H).

## Reusable Ingredients
- (span, replacement) directive 4-tuple with declared edit mode, decoupling policy from kernel.
- Closed-form delta-rotation of downstream Kpe slots under RoPE closure R(a)R(b)=R(a+b), so edits avoid re-prefilling the suffix.
- Ten-line truncation policy over the directive interface as a template for policy-driven context cleanup.

## Open Questions
- How do directive edits interact with prefix-hash or content-addressed caches shared across tenants?
- What policy-aggressiveness, benchmark and model range retains the +14.3 pp gain, which the paper leaves unmapped?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
A concrete serving-side interface through which a context or memory policy can command KV edits, the missing link between context management and agent-specific KV reuse. It is policy-agnostic and single-session, which leaves joint governance and multi-tenant cache effects open.

## Abstract (original)

> Modern KV cache management assumes the chatbot workload: prompts arrive once and the cache grows append-only, so prefix caching and forward-only eviction are correct by construction. Agentic LLMs break this assumption. Their conversations evolve through policy-driven editing: failed tool calls are retried, stale outputs dropped, trajectories pivoted. Two distinct cache problems result. First, identical content moves to new positions between turns, invalidating exact-prefix caches even though the underlying KV would still be valid; recent work on position-independent caching for MLA addresses this reuse problem. Second, and this paper's focus, a policy may need to direct the serving system to actively remove or replace a span of cached content and continue without re-prefilling everything that came after. No existing primitive offers this. Production agentic harnesses fall back to re-prefill on every edit, paying full prefix-recomputation cost; kernel-level eviction methods make their own decisions and cannot accept policy directives from outside the kernel. We introduce Leyline, a serving-side primitive that closes this gap. A declarative directive 4-tuple separates what to edit from how to preserve position correctness. The policy declares the edit and its mode (in-place splice or prefix-trimmed re-prefill for semantic forgetting); an architecture-agnostic interface routes to a per-architecture kernel that restores attention math via a closed-form RoPE-rotation correction. The splice kernel lifts replay cache-hit by +11.2 pp and cuts latency by up to 241 ms. A ten-line truncation rule routed through the same interface lifts agentic solve rate by +14.3 pp on debug-gym. The mechanism is open; the policy space it enables is the agenda.

