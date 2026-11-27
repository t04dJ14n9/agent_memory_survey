# Research Brief

## Problem Statement

Survey 2023–2026 research on large-model Agents along three coupled directions: Agent context management, Agent memory management, and KV-cache reuse in inference engines for Agent workloads. The survey's only purpose is to find the technical bottlenecks, gaps and paradigm limits that a new framework jointly governing Agent context, memory and cache could address. The full task, as given by the user on 2026-11-27, is below under "Full task".

## Background

The workspace already has related tracks whose summarized papers can seed the survey: `native_memory` (per-user parametric memory, forgetting and audited deletion), `engram_serving` (prefix caching with token-addressed memory dependencies), `deepinfer_research` (prefix caching for hybrid and sliding-window models) and `memory_design` (where conditional memory enters a model). Their `research-wiki/papers/` pages and `literature/pdfs/` are readable from here.

## Constraints

- Only original research from 2023–2026: top conferences, top journals, or arXiv.
- Agent scenarios only: multi-turn autonomous tasks, chained tool calls, long-horizon reasoning, cross-session iteration, dynamic memory updates. Ordinary dialogue, RAG and single-pass generation are out of scope except as contrast.
- Documents only; no experiments.
- Every claim cites a paper that was actually located and read (arXiv id, DOI or venue URL). Named systems the brief lists (Penelope, KVTether, AgentKVShift, Cache Engineering) must be found and verified; if one cannot be found, say so in the survey instead of describing it.

## What I'm Looking For

1. A complete, coherent survey document covering the three modules, each organized by the same five dimensions: development trajectory, method taxonomy, representative work in detail, advantages and disadvantages, existing bottlenecks.
2. A cross-cutting analysis of how context, memory and KV cache couple, and the evidence that no integrated end-to-end paradigm governs all three.
3. A pain-point list and a summary table of technical gaps.
4. The innovation entry points for the new framework: architecture, memory paradigm, cache-reuse mechanism.

## Non-Goals

- General LLM inference or static-generation KV-cache work with no Agent angle.
- Generic context or caching techniques from before 2023.
- Implementing or benchmarking the new framework.

## Full task

### Core Objective

Conduct a systematic investigation and review of the field of large-model-based Agents over the past three years (2023–2026), focusing on three interconnected core directions:

- Agent context mechanisms
- Agent memory management paradigms
- KV Cache reuse optimization for inference engines

The goal is to produce a comprehensive, in-depth, and well-structured research survey.

The sole core purpose of this survey is to identify existing technical bottlenecks, technical gaps, and paradigm limitations, thereby providing theoretical support, innovation entry points, and implementation evidence for developing a new dedicated framework specifically tailored to Agent context and memory systems. Ultimately, this framework should enable breakthroughs in capability and efficiency for general-purpose Agents in scenarios involving long-horizon interaction, multi-turn reasoning, tool invocation, and iterative task execution.

### Scope and Core Modules

This survey is strictly limited to the following three interrelated research areas. It focuses exclusively on Agent-specific scenarios, as distinct from general single-pass LLM generation and RAG retrieval scenarios. All investigation, analysis, and synthesis should center on the core characteristics of Agents: multi-turn continuous interaction, dynamic context iteration, long-term memory updates, frequent inference calls, and chained tool execution.

#### Module 1: Research on Agent Context Management (Recent Three Years)

1. Investigate mainstream technical paradigms and representative work from the past three years concerning Agent-specific context construction, pruning, concatenation, dynamic updating, and context-window extension.
2. Focus on context governance solutions in scenarios involving long-horizon Agent tasks, multi-turn dialogue, and multi-tool iteration. These include prefix reuse, suffix preservation, dynamic summarization, redundancy cleaning, and semantic context filtering.
3. Summarize the core pain points of existing context mechanisms, including:
   - High inference cost for long sequences
   - Invalid recomputation caused by context iteration
   - Context contamination from tool-returned information
   - Fragmentation of context across multi-turn interactions
   - Long-task interruption caused by context-window limits

#### Module 2: Research on Agent Memory Management Paradigms (Recent Three Years)

1. Systematically review research on hierarchical memory systems for Agents over the past three years, including the storage, retrieval, updating, forgetting, and distillation mechanisms of:
   - Transient context memory
   - Short-term working memory
   - Long-term structured memory
   - Episodic memory
   - Skill memory
2. Focus on Agent-specific memory-management innovations, including:
   - Memory lifecycle governance
   - Semantic memory filtering
   - Task-bound memory reuse
   - Cross-session memory transfer
   - Dynamic memory eviction strategies
3. Compare the applicable scenarios, performance advantages and disadvantages, and implementation limitations of different memory paradigms. Particular attention should be paid to analyzing the disconnect between memory systems, inference engines, and KV caches, and to summarizing the core deficiencies that prevent existing memory frameworks from adapting to dynamic Agent inference and continuously iterative tasks.

#### Module 3: KV Cache Reuse Optimization for Inference Engines (Agent-Specific Scenarios, Recent Three Years)

1. Focus exclusively on KV Cache research in Agent inference scenarios, excluding unrelated work on general LLM inference and static generation. Systematically review core technologies from the past three years for Agent-specific KV cache reuse, updating, eviction, compression, persistence, cross-turn reuse, and cross-task migration. These technologies include:
   - Prefix cache reuse
   - Semantic cache reuse
   - Lifecycle-aware cache management
   - Agent trajectory-specific cache optimization
   - Quantized caching
   - Distributed cache reuse
2. Investigate mainstream innovative work, including the Agent-specific KV cache architectures **Penelope**, **KVTether**, **AgentKVShift**, and **Cache Engineering**. Break down their core principles, adaptation logic, and technical advantages.
3. Perform an in-depth analysis of the core shortcomings of existing KV Cache solutions, including:
   - Failure to accommodate the hierarchical characteristics of Agent memory
   - Cache redundancy and invalidation in multi-turn reasoning
   - Cache misalignment caused by dynamic tool invocation
   - Low cache reuse rates in long-horizon tasks
   - Invalid recomputation caused by context iteration
   - Decoupling between cache management and Agent memory systems

### Core Survey Requirements

1. **Strict temporal scope:** Include only high-quality original research from 2023–2026 published at leading conferences, in leading journals, or on arXiv. Exclude outdated research on traditional LLM caching and generic context techniques.
2. **Strict scenario focus:** Center all analysis on multi-turn continuous autonomous Agent tasks, chained tool invocation, long-horizon reasoning, cross-session iteration, and dynamic memory updates. Clearly distinguish Agent scenarios from ordinary dialogue, RAG, and single-pass generation scenarios.
3. **Standardized structure:** Each module must follow the same five fixed dimensions:
   - Technology development trajectory
   - Classification of mainstream methods
   - Detailed analysis of representative work
   - Technical advantages and disadvantages
   - Core existing bottlenecks
4. **Cross-cutting analysis:** Focus on the coupling relationships among context mechanisms, memory management, and KV cache reuse. Identify their shared deficiencies and establish that the field currently lacks an integrated, end-to-end paradigm for jointly governing Agent context, memory, and caching.
5. **Innovation-oriented output:** The survey must conclude with a systematic summary of technical gaps, paradigm deficiencies, and unresolved key problems in the field. These findings should directly indicate the innovation opportunities for a new Agent-specific framework and provide clear directions for framework architecture design, mechanism innovation, and performance optimization.

### Final Deliverables

1. A complete, logically coherent, comprehensive survey document covering the field over the past three years, with a clear structure, rigorous classification, and no redundant or irrelevant content.
2. A list of existing technical pain points and a summary table of technical gaps, clearly identifying the core limitations of current Agent context, memory, and KV cache systems.
3. A distillation of the core innovation entry points for the new dedicated framework, supporting subsequent development and implementation of the overall architecture, memory paradigm, and cache-reuse mechanism.
4. All technical conclusions must be supported by corresponding frontier research findings from the past three years, ensuring professional rigor, current relevance, and novelty.
