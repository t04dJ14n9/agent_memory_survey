---
type: paper
node_id: paper:liu2026_pensieve_paradigm_stateful
title: "The Pensieve Paradigm: Stateful Language Models Mastering Their Own Context"
authors: ["Xiaoyuan Liu", "Tian Liang", "Dongyang Ma", "Deyu Zhou", "Haitao Mi", "Pinjia He", "Yan Wang"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2602.12108"
  doi: null
  s2: null
tags: ["cross-cutting", "c-m", "stateful-model"]
added: 2026-11-27T16:52:49Z
---

# The Pensieve Paradigm: Stateful Language Models Mastering Their Own Context

## One-line thesis
StateLM trains foundation models to manage their own state with memory tools (context pruning, document indexing, note-taking).

## Problem / Gap
_TODO._

## Method
_TODO._

## Key Results
_TODO._

## Assumptions
_TODO._

## Limitations / Failure Modes
_TODO._

## Reusable Ingredients
_TODO._

## Open Questions
_TODO._

## Claims
_TODO._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
_TODO._

## Abstract (original)

> In the world of Harry Potter, when Dumbledore's mind is overburdened, he extracts memories into a Pensieve to be revisited later. In the world of AI, while we possess the Pensieve-mature databases and retrieval systems, our models inexplicably lack the "wand" to operate it. They remain like a Dumbledore without agency, passively accepting a manually engineered context as their entire memory. This work finally places the wand in the model's hand. We introduce StateLM, a new class of foundation models endowed with an internal reasoning loop to manage their own state. We equip our model with a suite of memory tools, such as context pruning, document indexing, and note-taking, and train it to actively manage these tools. By learning to dynamically engineering its own context, our model breaks free from the architectural prison of a fixed window. Experiments across various model sizes demonstrate StateLM's effectiveness across diverse scenarios. On long-document QA tasks, StateLMs consistently outperform standard LLMs across all model scales; on the chat memory task, they achieve absolute accuracy improvements of 10% to 20% over standard LLMs. On the deep research task BrowseComp-Plus, the performance gap becomes even more pronounced: StateLM achieves up to 52% accuracy, whereas standard LLM counterparts struggle around 5%. Ultimately, our approach shifts LLMs from passive predictors to state-aware agents where reasoning becomes a stateful and manageable process.

