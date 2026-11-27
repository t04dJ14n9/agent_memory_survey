# Auto Review Log — SURVEY.md

- Run: run_20261128_8c2a42a2, started 2026-11-28
- Reviewer: Cursor bridge (`mcp__cursor__cursor` → `mcp__cursor__cursor-reply` on one thread), requested model `gemini-4-hydrogen-xhigh` (bridge reports "Gemini 4 Hydrogen 300K Extra High"), cwd = project root. Substituted for the Codex reviewer per user instruction.
- Executor: Claude Opus 5.5 (Anthropic) → reviewer family Google; different families.
- Difficulty: medium. Max rounds: 4. Stop rule (user instruction, overrides the skill's gate): stop when the score stops improving or after 4 rounds. `review_gate.py` has no Cursor route, so it is not used.
- Bridge test before Round 1: OK (reported "OK 10" for SURVEY.md's top-level sections).
- Artifact under review: `SURVEY.md` (documents-only survey; no experiments). Evidence for reviewers: `research-wiki/papers/` (each page has the fetched arXiv abstract), `notes/`, `RESEARCH_BRIEF.md`, `LOG.md`.
