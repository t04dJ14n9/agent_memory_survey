---
type: paper
node_id: paper:chhikara2025_mem0_building_productionready
title: "Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory"
authors: ["Prateek Chhikara", "Dev Khant", "Saket Aryan", "Taranjeet Singh", "Deshraj Yadav"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2504.19413"
  doi: null
  s2: null
tags: ["m2-memory", "update", "production"]
added: 2026-11-27T16:36:15Z
---

# Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory

## One-line thesis
Mem0 extracts candidate facts and applies LLM-chosen ADD/UPDATE/DELETE/NOOP against similar stored memories (graph variant Mem0g); on LOCOMO it reports 91% lower p95 latency and >90% token savings vs full context.

## Problem / Gap
Fixed context windows prevent coherent multi-session conversation: histories outgrow even large windows, real conversations lack thematic continuity so key facts get buried in irrelevant tokens, and attention degrades over distant tokens. Full-context processing is accurate but costly in tokens and latency, and existing memory systems are weaker or slower.

## Method
Mem0 has two phases. Extraction: an LLM reads the new message pair plus an asynchronously refreshed conversation summary and the last m=10 messages, and emits candidate facts. Update: for each fact the top s=10 similar memories are retrieved by embedding, and the LLM picks ADD, UPDATE, DELETE or NOOP through a tool call. Mem0g stores memories as a directed labeled graph (entity nodes, relation triplets in Neo4j), with an LLM conflict resolver that marks obsolete relationships invalid instead of deleting them, and entity-centric plus semantic-triplet retrieval.

## Key Results
- LOCOMO overall J (Table 2, GPT-4o-mini): Mem0 66.88 and Mem0g 68.44 vs OpenAI memory 52.90, A-Mem 48.38, Zep 65.99, LangMem 58.10; the strongest RAG variant peaks around 61%.
- Versus the full-context baseline (26031 tokens, J 72.90, total p95 latency 17.117 s): Mem0 uses 1764 tokens at p95 1.440 s and Mem0g 3616 tokens at p95 2.590 s, so full context keeps a slight accuracy edge.
- Per category, Zep leads open-domain (J 76.60 vs Mem0g 75.71, Mem0 72.93), and Mem0g does not beat Mem0 on multi-hop; Mem0g gets the best temporal J (58.13 vs 55.51).

## Assumptions
- Conversational workload: LOCOMO, 10 long multi-session conversations (about 600 dialogues and 26000 tokens each) with about 200 questions each; the adversarial category is excluded for lack of ground truth.
- GPT-4o-mini for all LLM operations (extraction, update, answering), a dense-embedding vector database, Neo4j for Mem0g; accuracy judged by an LLM (J) averaged over 10 runs.
- Mem0 processes messages incrementally in pairs; latency is measured as search and total response time, not GPU-level serving metrics.

## Limitations / Failure Modes
- Admitted trade-offs: full context still scores highest J (about 73%); Mem0g adds latency (search 0.476 s vs Mem0 0.148 s p50) and its graph gives no gain on multi-hop or single-hop questions; future work targets graph latency, hierarchical memory, better consolidation, and domains beyond conversation (procedural reasoning, multimodal).
- Evaluated only on conversational LOCOMO with one model; agent tool-use or environment trajectories are not evaluated (not evaluated).
- Memory insertion and retrieval are decided by LLM calls on every message pair, and no interaction with KV-cache reuse is analysed (not evaluated).

## Reusable Ingredients
- LLM-driven ADD/UPDATE/DELETE/NOOP update step over top-s similar memories, replacing a separate classifier.
- Extraction prompt that combines an asynchronously maintained conversation summary with a recency window of recent messages.
- Graph variant that invalidates (rather than deletes) conflicting relationships to support temporal reasoning.

## Open Questions
- Can retrieved memories be injected so that the prompt prefix stays stable and cacheable, instead of changing per query?
- Do the extraction and update steps hold up on agent-trajectory workloads (tool calls, procedural knowledge) rather than dialogue facts?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
A widely used production memory baseline in the memory-management module, defining the extract-then-update lifecycle and the token/latency accounting against full context. Memory here is decoupled from the serving engine, so how retrieved memory shapes prompt prefixes and KV-cache reuse is an open entry point for a joint framework.

## Abstract (original)

> Large Language Models (LLMs) have demonstrated remarkable prowess in generating contextually coherent responses, yet their fixed context windows pose fundamental challenges for maintaining consistency over prolonged multi-session dialogues. We introduce Mem0, a scalable memory-centric architecture that addresses this issue by dynamically extracting, consolidating, and retrieving salient information from ongoing conversations. Building on this foundation, we further propose an enhanced variant that leverages graph-based memory representations to capture complex relational structures among conversational elements. Through comprehensive evaluations on LOCOMO benchmark, we systematically compare our approaches against six baseline categories: (i) established memory-augmented systems, (ii) retrieval-augmented generation (RAG) with varying chunk sizes and k-values, (iii) a full-context approach that processes the entire conversation history, (iv) an open-source memory solution, (v) a proprietary model system, and (vi) a dedicated memory management platform. Empirical results show that our methods consistently outperform all existing memory systems across four question categories: single-hop, temporal, multi-hop, and open-domain. Notably, Mem0 achieves 26% relative improvements in the LLM-as-a-Judge metric over OpenAI, while Mem0 with graph memory achieves around 2% higher overall score than the base configuration. Beyond accuracy gains, we also markedly reduce computational overhead compared to full-context method. In particular, Mem0 attains a 91% lower p95 latency and saves more than 90% token cost, offering a compelling balance between advanced reasoning capabilities and practical deployment constraints. Our findings highlight critical role of structured, persistent memory mechanisms for long-term conversational coherence, paving the way for more reliable and efficient LLM-driven AI agents.

