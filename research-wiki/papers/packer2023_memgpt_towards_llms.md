---
type: paper
node_id: paper:packer2023_memgpt_towards_llms
title: "MemGPT: Towards LLMs as Operating Systems"
authors: ["Charles Packer", "Sarah Wooders", "Kevin Lin", "Vivian Fang", "Shishir G. Patil", "Ion Stoica", "Joseph E. Gonzalez"]
year: 2023
venue: "arXiv"
external_ids:
  arxiv: "2310.08560"
  doi: null
  s2: null
tags: ["m1-context", "m2-memory", "os-paging", "2023"]
added: 2026-11-27T16:26:03Z
---

# MemGPT: Towards LLMs as Operating Systems

## One-line thesis
MemGPT pages text between a bounded main context (system instructions, working context, FIFO queue) and external recall/archival storage via self-issued function calls, with memory-pressure warnings before queue eviction.

## Problem / Gap
Fixed-length context windows limit extended conversations and document analysis, and long-context models struggle to use extra context effectively while self-attention cost grows quadratically. The paper seeks the illusion of unbounded context with fixed-context models.

## Method
Virtual context management: main context (system instructions, working context, a FIFO queue) is paged against external recall and archival storage by function calls the LLM issues itself. A queue manager inserts a "memory pressure" system message at a warning token count (e.g. 70% of the window) so the model can save data, and at the flush count (e.g. 100%) evicts messages (e.g. 50% of the window) into a new recursive summary while storing them in recall storage. Heartbeat-chained function calls (request_heartbeat=true) allow multi-step retrieval, and retrieval is paginated to avoid overflow.

## Key Results
- Deep memory retrieval on Multi-Session Chat: accuracy GPT-4 32.1% to 92.5% with MemGPT, GPT-4 Turbo 35.3% to 93.4%, GPT-3.5 Turbo 38.7% to 66.9% (fixed-context baselines see a lossy summary of the past five sessions).
- Nested key-value retrieval (140 UUID pairs, about 8k tokens): GPT-4 and GPT-4 Turbo hit 0% accuracy by 3 nesting levels and GPT-3.5 0% at 1, while MemGPT with GPT-4 is unaffected by nesting level.
- Document QA (NaturalQuestions-Open, 2018 Wikipedia dump): MemGPT performance is unaffected by the number of retrieved documents, whereas fixed-context baselines are capped by the retriever and truncation.

## Assumptions
- LLM supports function calling and follows system-instruction prompts describing the memory hierarchy (no fine-tuning stated); evaluated with OpenAI GPT-3.5 Turbo, GPT-4 and GPT-4 Turbo.
- Evaluated on conversational (MSC) and document-analysis tasks; the context is re-assembled into a single prompt string at every inference cycle.
- External storage is retrieved by embedding-based similarity search (paginated).

## Limitations / Failure Modes
- Paper reports MemGPT with GPT-4 Turbo and GPT-3.5 begin to drop off at 2 nesting levels from failing to perform enough lookups, and MemGPT with GPT-4 Turbo does worse than with GPT-4 on nested KV.
- Document QA remains hard because embedding-based retrieval often ranks the golden document outside the first dozen results.
- No latency, token-cost or KV-cache/prefix-reuse measurement is reported; repeated context re-assembly and flushes are not analyzed for cache effects (not evaluated).

## Reusable Ingredients
- Memory-pressure warning at a soft token threshold, then forced flush with recursive summary, as a two-level eviction trigger.
- Tiered context layout (system instructions, working context, FIFO queue) with separate recall and archival stores.
- Heartbeat-based function chaining for multi-step retrieval inside a bounded window.

## Open Questions
- How much prefix-cache reuse is lost when queue flushes and working-context edits rewrite the prompt prefix each cycle?
- Can the memory-pressure trigger be driven by serving-side signals rather than a fixed share of the context window?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
The 2023 origin of OS-style paging between context and external memory, and the baseline for the survey's context-memory coupling. It manages context purely at the text level and ignores KV-cache cost, which anchors the case for cache-aware governance.

## Abstract (original)

> Large language models (LLMs) have revolutionized AI, but are constrained by limited context windows, hindering their utility in tasks like extended conversations and document analysis. To enable using context beyond limited context windows, we propose virtual context management, a technique drawing inspiration from hierarchical memory systems in traditional operating systems that provide the appearance of large memory resources through data movement between fast and slow memory. Using this technique, we introduce MemGPT (Memory-GPT), a system that intelligently manages different memory tiers in order to effectively provide extended context within the LLM's limited context window, and utilizes interrupts to manage control flow between itself and the user. We evaluate our OS-inspired design in two domains where the limited context windows of modern LLMs severely handicaps their performance: document analysis, where MemGPT is able to analyze large documents that far exceed the underlying LLM's context window, and multi-session chat, where MemGPT can create conversational agents that remember, reflect, and evolve dynamically through long-term interactions with their users. We release MemGPT code and data for our experiments at https://memgpt.ai.

