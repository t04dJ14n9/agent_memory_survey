---
type: paper
node_id: paper:ruan2026_folio_recoverable_multiresolution
title: "Folio: Recoverable Multi-Resolution Context Folding for Long-Horizon Language Agents"
authors: ["Yubo Ruan", "Tao Peng", "Jiao Zhang", "Chuanguo Ma", "Lei Xu", "Han Zhou", "Wenwu Wang", "Xiafei Lv", "Xingjie Zhou", "Guiju Fan", "Hao Wang", "Fenghui Zhang", "Mao Miao", "Shuo Li"]
year: 2026
venue: "arXiv"
external_ids:
  arxiv: "2611.16627"
  doi: null
  s2: null
tags: ["m1-context", "folding", "recoverable"]
added: 2026-11-27T16:26:51Z
---

# Folio: Recoverable Multi-Resolution Context Folding for Long-Horizon Language Agents

## One-line thesis
Folio folds agent history into three linked, recoverable levels (turn note, event manifest, source records) programmatically, solving 66/75 LOCA-bench tasks vs 54 for model-written compaction.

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

> Long-horizon language agents accumulate tool results and replies until the history no longer fits the context window. Current agents shrink this history by having a model summarize it, so each compaction rereads and rewrites the history it replaces, and cache-aware triggers decide when to compact while taking the size of the result as given. We present Folio, a context manager that records, folds, and recovers history through one set of handles. While the agent runs, Folio records three linked levels: a short turn note the model writes as part of its ordinary reply (L1), an event manifest of every call written by the runtime (L2), and the captured source records (L3). Because these views already exist, the runtime folds the context programmatically, selecting coarser views for older turns. The fold prints the handles that index L2 and L3, so recovery tools that read bounded pages, compute over full text in files, and keep findings in a persistent dossier reach the evidence the agent needs with little added input. The fold trigger prices an explicit landing point that includes the retained budget. On 75 LOCA-bench tasks with DeepSeek-V4-Pro behind every system, Folio solves 66 tasks against 54 for the same runtime with model-written compaction and 49-59 for Claude Code, Codex, and SoL-Pi, in about half their working time, at 2.4 times lower cost than that runtime; each fold takes a median of 0.6 seconds.

