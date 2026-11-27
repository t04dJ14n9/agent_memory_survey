---
type: paper
node_id: paper:devoto2026_letting_models_manage
title: "Letting Models Manage Their Own Context: Where We Stand"
authors: ["Alessio Devoto", "Avinash Vem", "Tara Safavi", "Sanjay Kariyappa", "Yu-Hsuan Tseng", "Paul Furgale", "Ricardo Silveira Cabral"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2611.34147"
  doi: null
  s2: null
tags: ["cross-cutting", "c-k", "model-driven-context"]
added: 2026-11-27T16:52:45Z
---

# Letting Models Manage Their Own Context: Where We Stand

## One-line thesis
Model-driven compaction via a context API beats harness-triggered summarization at tight budgets, and engines can reuse the KV of the unchanged part of an edited context (prefill up to 15% less per request).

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

> Agent harnesses today manage context on the model's behalf: when the window fills, the harness triggers a compaction that summarizes the history. We study the alternative, \emph{model-driven} context management, in which the model itself decides when and what to compact through a context API. We gave models control over their own context in \nooa, NVIDIA's open source agent harness, and compared the two strategies on document research and machine learning engineering across context budgets from 8K to 512K tokens. Models that use the context API effectively reach higher accuracy, often with fewer input tokens, especially at tight budgets: \textbf{GPT 6.1 nearly triples its score at a 32K budget} on OfficeQA Pro v2 (21\%~$\rightarrow$~56\%), and \textbf{Kimi gains with up to 41\% fewer input tokens}. Models differ widely, however, in how often they use the API, how aggressively they compact, and when they start compacting, and prompt changes shift that timing. Finally, we show that \textbf{inference engines can make model-driven edits cheaper}: by reusing the KV cache of the unchanged suffix after an edit, \textbf{we cut prefill compute by up to 15\% per request with no measurable change in accuracy}. Together, these results point to a new co-design frontier: models trained to manage their own context, served by inference engines that support KV cache editing.

