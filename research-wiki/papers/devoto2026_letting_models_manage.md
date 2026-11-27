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
Giving models a context API for self-managed compaction helps some models at tight budgets (GPT 6.1: 21%→56% at 32K on OfficeQA Pro v2) but not uniformly; engines can reuse the KV of the unchanged suffix after an edit (prefill up to 15% less per request).

## Problem / Gap
Harnesses trigger context compaction by a fixed heuristic when the window fills, which can be lossy, and any context edit invalidates the engine's KV cache from the edit onward, so a shorter context is not automatically cheaper. It is unclear whether current models can manage their own context effectively and whether engines can make such edits cheap.

## Method
The authors give models NOOA's context API (a collapse call that replaces an event range with a summary, with originals archived and retrievable by tag), a live context-usage indicator, an instruction to consider compacting only at 85% usage, and a context-pressure warning. This is compared with harness-driven compaction at 80% of the budget (keeping the initial instructions and the 10 most recent events) on OfficeQA Pro v2 and MLE-bench Lite across budgets from 8K to 512K, with four models. They also pair the API with a suffix KV reuse prototype in SGLang (Qwen3.6-27B) that reuses the KV of the unchanged suffix after an edit instead of recomputing it.

## Key Results
- OfficeQA Pro v2 at a 32K budget: GPT-6.1 Sol score 21% to 56% (nearly 3x) under model-driven vs. harness-driven; Kimi K3 processes 41% fewer cumulative input tokens (36M vs. 62M) with score 43% vs. 41%.
- Models differ: GPT, Kimi and DeepSeek call the API in 42-53% of tasks, Claude Opus 5.5 in 4%; median request shrink per compaction is 3.7x for GPT vs. 1.5x for Opus; gains shrink as the budget grows and are much smaller on MLE-bench Lite.
- Suffix KV reuse vs. standard prefix caching (Qwen3.6-27B, 32K context; MLE-bench Lite, OfficeQA Pro, DeepSWE): prefill compute per request cut by 4-15% with no measurable impact on task accuracy; largest on OfficeQA Pro (+15.1% ± 0.8 under model-driven).

## Assumptions
- Context pressure is simulated by shrinking the context budget (8K to 512K) as a proxy for longer tasks; a fallback drops the oldest events if a request exceeds the budget.
- Suffix KV reuse is an approximation to full recomputation, aimed at preserving useful model state while reducing serving compute work; the models are assumed able to use a context API they were not necessarily trained on.

## Limitations / Failure Modes
- Small benchmarks (90 questions in OfficeQA Pro v2, 22 competitions in MLE-bench Lite), four models of unknown training; the explanation for GPT's stronger results is a conjecture, not a tested claim.
- Suffix KV reuse was evaluated with one open model (Qwen3.6-27B) in one serving engine; prefill compute was measured, not end-to-end latency or cost.
- Model-dependent behavior: Opus rarely uses the API, and "context anxiety" makes Kimi and DeepSeek compact early (without the timing instruction they score about 8 points below the harness baseline at budgets of 128K and above).

## Reusable Ingredients
- A model-facing context API with archive-by-tag (collapse a range into a summary, retrieve originals) plus a live usage indicator and pressure warning.
- Suffix KV reuse after a context edit as a serving primitive (approximate), measured by prefill-token reduction per request and task-reward delta.
- Evaluation protocol: sweep context budgets to vary context pressure, and plot score against cumulative input tokens.

## Open Questions
- Can models be trained to decide when and what to compact so the capability is reliable across models (the paper names this as a direction)?
- How should serving release KV entries that edited context no longer needs, and what does approximate suffix reuse do to accuracy at longer horizons and with other models?

## Claims
_No claims tracked yet — populate via /proof-checker._

## Connections
_Edges are recorded in `graph/edges.jsonl`; summarize here for human readers._

## Relevance to This Project
Empirical evidence for coupling a context-management policy (model-driven compaction) with a KV-cache mechanism (suffix reuse after edits), a direct instance of the context-KV link the survey examines. It does not involve persistent agent memory, so the memory leg of a jointly governed framework remains outside its scope.

## Abstract (original)

> Agent harnesses today manage context on the model's behalf: when the window fills, the harness triggers a compaction that summarizes the history. We study the alternative, \emph{model-driven} context management, in which the model itself decides when and what to compact through a context API. We gave models control over their own context in \nooa, NVIDIA's open source agent harness, and compared the two strategies on document research and machine learning engineering across context budgets from 8K to 512K tokens. Models that use the context API effectively reach higher accuracy, often with fewer input tokens, especially at tight budgets: \textbf{GPT 6.1 nearly triples its score at a 32K budget} on OfficeQA Pro v2 (21\%~$\rightarrow$~56\%), and \textbf{Kimi gains with up to 41\% fewer input tokens}. Models differ widely, however, in how often they use the API, how aggressively they compact, and when they start compacting, and prompt changes shift that timing. Finally, we show that \textbf{inference engines can make model-driven edits cheaper}: by reusing the KV cache of the unchanged suffix after an edit, \textbf{we cut prefill compute by up to 15\% per request with no measurable change in accuracy}. Together, these results point to a new co-design frontier: models trained to manage their own context, served by inference engines that support KV cache editing.

