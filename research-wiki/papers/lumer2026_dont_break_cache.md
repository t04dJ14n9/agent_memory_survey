---
type: paper
node_id: paper:lumer2026_dont_break_cache
title: "Don't Break the Cache: An Evaluation of Prompt Caching for Long-Horizon Agentic Tasks"
authors: ["Elias Lumer", "Faheem Nizar", "Akshaya Jangiti", "Kevin Frank", "Anmol Gulati", "Mandar Phadate", "Vamse Kumar Subbiah"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2601.06007"
  doi: null
  s2: null
tags: ["m1-context", "m3-kv", "prompt-caching", "analysis"]
added: 2026-11-27T16:26:36Z
---

# Don't Break the Cache: An Evaluation of Prompt Caching for Long-Horizon Agentic Tasks

## One-line thesis
Evaluates provider prompt caching for long-horizon agents: 41-80% API cost and 13-31% TTFT savings, with system-prompt-only or tool-result-excluding cache boundaries beating naive full-context caching.

## Problem / Gap
Providers (OpenAI, Anthropic, Google) offer prompt caching that reuses KV tensors for repeated prefixes, but the paper states no prior work quantifies its cost savings or compares caching strategies for multi-turn agentic tasks. Agentic contexts interleave a stable system prompt with dynamic, session-specific tool results, which complicates cache reuse.

## Method
A research agent built with Deep Agents runs DeepResearch Bench tasks against provider APIs under four cache conditions: No Cache (a UUID prepended to the system prompt), Full Context, System Prompt Only (UUID after the system prompt), and Exclude Tool Results (UUIDs after the system prompt and after each tool result). Unique-identifier insertion controls cache boundaries; cost is computed from reported standard, cache-read and cache-write token counts, and TTFT from streaming responses, with t-tests against the no-cache baseline. Ablations vary prompt size (500 to 50,000 tokens) and tool call count (3 to 50).

## Key Results
- Best cache mode vs no-cache (Table 1, 10,000-token system prompt, n=40 sessions per condition): GPT-5.2 79.6% cost and 13.0% TTFT reduction (Excl. Tool Results); Claude Sonnet 4.5 78.5% and 22.9%; Gemini 2.5 Pro 41.4% and 6.1%; GPT-4o 45.9% and 30.9% (all System Prompt, p < 0.05).
- Naive Full Context caching can hurt latency: GPT-4o TTFT -8.8% (regression) vs +30.9% with System Prompt Only; Gemini 2.5 Pro Excl. Tool Results gives -2.9% TTFT and 27.8% cost savings.
- Ablation: at 50,000 tokens GPT-5.2 saves 89% cost ($0.253 to $0.029) and Claude Sonnet 4.5 saves 88% ($0.667 to $0.080); cost savings stay roughly flat across tool counts (GPT-5.2 about 77-81%).

## Assumptions
- Black-box provider APIs (GPT-5.2, GPT-4o, Claude Sonnet 4.5, Gemini 2.5 Pro) with provider-managed caching, minimum token thresholds (1,024 to 4,096) and TTLs from 5 minutes to 24 hours; no access to serving internals.
- Workload: web-search deep-research sessions (DeepResearch Bench, 100 PhD-level tasks) with a 10,000-token static system prompt; each session starts with a fresh context, so cache benefit is measured within a session, not across sessions.

## Limitations / Failure Modes
- Admitted: TTFT measurements are noisy from server load, network and provider infrastructure; the ablation shows higher TTFT variance than the main study (e.g. Claude Sonnet 4.5 TTFT gain falls from 19% at 3 tools to 5% at 50), and the ablation is run on three models.
- Cost gains come mostly from the large static system prompt; the setup keeps it large relative to tool content, so gains from caching conversation history and tool calls are small ("marginal incremental benefit").
- Interaction with context management (summarizing or pruning old tool calls) is discussed only qualitatively, and no end-task answer quality is reported (not evaluated).

## Reusable Ingredients
- UUID insertion to force cache breaks at controlled boundaries, giving No Cache / Full Context / System Prompt Only / Exclude Tool Results conditions on black-box APIs.
- Cost accounting that separates standard input, cache-read and cache-write tokens, plus TTFT from streaming, with a 24-hour wait between conditions so cache entries expire.
- Practical rules: place dynamic content (timestamps, user info) at the end of the system prompt, keep a fixed tool set instead of dynamic function calling, and exclude dynamic tool results from the cached prefix.

## Open Questions
- How much of the cost saving survives when the cacheable static prefix is small relative to accumulated tool results, or when old tool calls are summarized or pruned mid-session?
- Can cache boundaries be placed adaptively per session (rather than fixed by UUIDs) to avoid cache-write overhead on content that will not be reused?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Gives measured, provider-level evidence that where context boundaries fall determines cache benefit in agentic sessions, and notes that summarizing or pruning old tool calls breaks cached representations. This supports the survey's premise that context management and cache reuse must be governed together rather than separately.

## Abstract (original)

> Recent advancements in Large Language Model (LLM) agents have enabled complex multi-turn agentic tasks requiring extensive tool calling, where conversations can span dozens of API calls with increasingly large context windows. However, although major LLM providers offer prompt caching to reduce cost and latency, its benefits for agentic workloads remain underexplored in the research literature. To our knowledge, no prior work quantifies these cost savings or compares caching strategies for multi-turn agentic tasks. We present a comprehensive evaluation of prompt caching across three major LLM providers (OpenAI, Anthropic, and Google) and compare three caching strategies, including full context caching, system prompt only caching, and caching that excludes dynamic tool results. We evaluate on DeepResearch Bench, a multi-turn agentic benchmark where agents autonomously execute real-world web search tool calls to answer complex research questions, measuring both API cost and time to first token (TTFT) across over 500 agent sessions with 10,000-token system prompts. Our results demonstrate that prompt caching reduces API costs by 41-80% and improves time to first token by 13-31% across providers. We find that strategic prompt cache block control, such as placing dynamic content at the end of the system prompt, avoiding dynamic traditional function calling, and excluding dynamic tool results, provides more consistent benefits than naive full-context caching, which can paradoxically increase latency. An ablation study across prompt sizes (500-50,000 tokens) and tool call counts (3-50) demonstrates universal linear cost and TTFT benefits, after the provider caching token minimum, and reveal provider-specific strategy discrepancies across variants. We provide nuanced discussion and guidance for implementing prompt caching in production agentic systems.

