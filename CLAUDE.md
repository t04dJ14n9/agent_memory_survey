# agent_memory_survey project

Parent `../AGENTS.md` and `../CLAUDE.md` apply. Start `claude` here, never at the workspace root.

- Goal: a literature survey of Agent context management, Agent memory management and Agent-specific KV-cache reuse (2023–2026), ending in a gap table and innovation entry points for a new Agent context/memory framework. Full task: `RESEARCH_BRIEF.md`.
- This is a documents-only project on the CVM's local disk: no code, datasets or experiments. Do not read or scan `/apdcephfs` (slow FUSE mount).
- ARIS skills are installed in `.claude/skills/` (shared clone `../aris_repo`, upstream main). Knowledge base: `research-wiki/` (helper `.aris/tools/research_wiki.py` or `../aris_repo/tools/research_wiki.py`). Downloaded PDFs go in `literature/pdfs/`.
- Reviewer: the Cursor bridge (`mcp__cursor__cursor` / `mcp__cursor__cursor-reply`, loaded from `.aris/mcp-cursor.json`), model `gemini-4-hydrogen-xhigh`. Wherever an ARIS skill calls the Codex reviewer (`mcp__codex__codex`), call the Cursor bridge instead with the same prompt, passing file paths rather than pasted content, and `cwd` set to this folder.
- Related papers already summarized in sibling tracks: `../native_memory/research-wiki/papers/`, `../engram_serving/research-wiki/papers/`, `../deepinfer_research/research-wiki/papers/`, `../memory_design/research-wiki/papers/` (PDFs in each track's `literature/pdfs/`). Read them; do not edit them.
- Commit here when a stage is done; nothing is pushed.

## Paper Library

literature/pdfs/
