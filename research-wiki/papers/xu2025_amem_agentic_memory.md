---
type: paper
node_id: paper:xu2025_amem_agentic_memory
title: "A-MEM: Agentic Memory for LLM Agents"
authors: ["Wujiang Xu", "Zujie Liang", "Kai Mei", "Hang Gao", "Juntao Tan", "Yongfeng Zhang"]
year: 2025
venue: "arXiv"
external_ids:
  arxiv: "2502.12110"
  doi: null
  s2: null
tags: ["m2-memory", "structured-memory", "update"]
added: 2026-11-27T16:36:11Z
---

# A-MEM: Agentic Memory for LLM Agents

## One-line thesis
A-MEM organizes agent memory as Zettelkasten-style notes with keywords, tags and links, and updates older notes when new memories arrive (memory evolution).

## Problem / Gap
Existing agent memory systems require developers to predefine storage structures, storage points and retrieval timing; even graph-database memory (Mem0) relies on predefined schemas and relationships. This limits adaptability, so new knowledge can only be categorized within a preset framework and generalization to new environments suffers.

## Method
Each interaction becomes a note mi = {content, timestamp, LLM-generated keywords, tags and contextual description, embedding, links}, with the embedding computed over content, keywords, tags and description. Link generation retrieves the top-k nearest notes by cosine similarity and an LLM decides which links to create. Memory evolution then has the LLM rewrite the context, keywords and tags of those neighbor notes (m*j replaces mj). Retrieval embeds the query and returns the top-k notes by cosine similarity (k=10 mainly).

## Key Results
- Cost: about 1,200 tokens per memory operation, an 85-93% token reduction vs LoCoMo and MemGPT (16,900 tokens); under $0.0003 per memory operation via commercial APIs; processing averages 5.4 s with GPT-4o-mini and 1.1 s with locally hosted Llama 3.2 1B on a single GPU.
- DialSim (A-MEM vs LoCoMo vs MemGPT): F1 3.45 vs 2.55 vs 1.18 (35% over LoCoMo, 192% over MemGPT).
- Ablation on GPT-4o-mini, Multi Hop F1: 9.65 without link generation and memory evolution, 21.35 without memory evolution, 27.02 for full A-MEM.

## Assumptions
- Conversational long-term memory workload: LoCoMo (9K-token conversations over up to 35 sessions, 7,512 QA pairs) and DialSim (about 350,000 tokens, 1,300 sessions); metrics are F1, BLEU-1 and four others, not an LLM judge.
- Six foundation models (GPT-4o-mini and others; small models via Ollama/LiteLLM) with all-minilm-l6-v2 embeddings; each new memory needs several LLM calls (note construction, link generation, evolution).

## Limitations / Failure Modes
- Admitted: memory organization quality depends on the underlying LLM, which may generate different descriptions or links; only text is handled (multimodal extension is future work).
- Admitted in results: on GPT models, LoCoMo and MemGPT do better in categories such as Open Domain and Adversarial; A-MEM's advantage is on Multi Hop.
- Memory evolution rewrites stored notes in place, and no interaction with prompt-prefix stability or KV-cache reuse is analysed (not evaluated); only retrieval top-k is used with no forgetting or capacity control described (not evaluated).

## Reusable Ingredients
- Zettelkasten-style note schema (content, timestamp, keywords, tags, contextual description, embedding, links) built by an LLM at write time.
- Two-step write path: embedding top-k candidate filter followed by an LLM decision for link generation, then LLM-driven evolution of neighbor notes.
- Ablation design that separates link generation (LG) from memory evolution (ME).

## Open Questions
- Does repeated in-place evolution of notes cause drift or loss of the original information, and how can it be bounded (not evaluated in the paper)?
- Can note updates be batched or versioned so that retrieved-memory context stays cache-friendly across turns?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Canonical structured, self-evolving memory baseline for the memory-management module, whose write path (link generation and memory evolution) defines the update operations a joint framework would need to schedule. Its LLM-based in-place note rewriting is the kind of memory mutation whose effect on prompt prefixes and cache reuse the survey should examine.

## Abstract (original)

> While large language model (LLM) agents can effectively use external tools for complex real-world tasks, they require memory systems to leverage historical experiences. Current memory systems enable basic storage and retrieval but lack sophisticated memory organization, despite recent attempts to incorporate graph databases. Moreover, these systems' fixed operations and structures limit their adaptability across diverse tasks. To address this limitation, this paper proposes a novel agentic memory system for LLM agents that can dynamically organize memories in an agentic way. Following the basic principles of the Zettelkasten method, we designed our memory system to create interconnected knowledge networks through dynamic indexing and linking. When a new memory is added, we generate a comprehensive note containing multiple structured attributes, including contextual descriptions, keywords, and tags. The system then analyzes historical memories to identify relevant connections, establishing links where meaningful similarities exist. Additionally, this process enables memory evolution - as new memories are integrated, they can trigger updates to the contextual representations and attributes of existing historical memories, allowing the memory network to continuously refine its understanding. Our approach combines the structured organization principles of Zettelkasten with the flexibility of agent-driven decision making, allowing for more adaptive and context-aware memory management. Empirical experiments on six foundation models show superior improvement against existing SOTA baselines. The source code for evaluating performance is available at https://github.com/WujiangXu/A-mem, while the source code of the agentic memory system is available at https://github.com/WujiangXu/A-mem-sys.

