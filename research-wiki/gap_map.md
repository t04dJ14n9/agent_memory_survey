# Gap Map

_Field gaps with stable IDs. Mirrors SURVEY.md §6 (2026-11-28). "Closest work" papers are linked by `addresses_gap` edges in `graph/edges.jsonl` (partial coverage only)._

| ID | Gap | Status |
|---|---|---|
| G1 | Unified object model across context, memory and KV (one ID/dependency graph spanning harness objects, memory records and KV pages) | unresolved |
| G2 | Shared cross-layer lifecycle with propagation of dead/suspended/consolidated/deleted states | unresolved |
| G3 | Cross-layer consistency and deletion guarantees (rollback/forget complete only when transcript, memory and KV agree; audited) | unresolved |
| G4 | Memory-tier-aware, position-independent KV residency with staleness tracking inside a shared serving engine | unresolved |
| G5 | Edit-as-cache-operation covering both context edits and memory updates, with history-aware reuse matching | partially addressed (context side only) |
| G6 | Semantic, plan-aware "future-use" retention signal shared by context, memory and KV policies | partially addressed (per layer) |
| G7 | Cache-aware context and memory policies that optimize measured TTFT/JCT and hit ratio rather than tokens | partially addressed (context side) |
| G8 | Memory maintenance (consolidation, KV re-encoding, prefetch) scheduled into tool-idle windows | unresolved |
| G9 | Semantic (token-different) KV reuse and cross-task KV migration for agents | unresolved |
| G10 | Load stability (budgeting/admission) that accounts for memory and context policies | partially addressed (KV only) |
| G11 | Memory-native models with servable, rollback-able, deletable state | unresolved |
| G12 | Cross-layer benchmark with fixed budgets and consistency audits | unresolved |
