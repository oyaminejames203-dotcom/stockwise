
---
name: inventory-stock-lifecycle
description: Use When implementing or changing product catalogues, product variations, units and conversions, opening inventory, stock quantities, reservations, stock movements, stock adjustments, damaged/unavailable quantities, low-stock calculations, or inventory-related server logic. Covers the inventory and stock domain across the existing app folders, especially product, inventory, stock, reservation, adjustment, and movement modules.
---

Load When: Manual. Load for tasks involving products, inventory quantities, stock states, reservations, adjustments, movements, units, or low-stock behavior.
Skip When: The task has no product, stock, reservation, movement, unit, adjustment or low-stock effect. For purchase, sale, order or production work that changes stock, load this skill alongside `transaction-lifecycle`.

# Purpose
Give the agent a focused implementation method for inventory state and movement work. The PRD remains the authority for product behavior; this skill supplies implementation guidance only.

# Source of truth
Before coding, read the relevant requirements in `docs/PRD.md`, especially §§4 C1–C10, I1–I2, 5.1 and 11. Check §12 and §13 for unresolved decisions and release gates. Follow `AGENTS.md` for stack, repository conventions, permissions, testing and completion reporting.

# Instructions
1. Identify the exact inventory requirement and its Done When condition. Inspect existing product, variation, unit, stock and movement code before changing anything.
2. Check whether the affected behavior is blocked by a founder decision or release gate. Do not infer missing/lost stock treatment, stock valuation, unit precision, rounding, or the proposed available-to-sell formula.
3. Keep inventory rules in the established server-side domain/application layer. Keep UI components focused on presentation. Validate untrusted input at the server boundary.
4. Treat stock changes as traceable movements linked to their originating action. Avoid unexplained direct quantity overwrites. Preserve the source and history needed to explain the current state.
5. For operations that affect multiple stock records or states, use a database transaction so all related changes succeed together or none are saved. Prevent retries from applying the stock change twice, following `AGENTS.md`.
6. Check product and variation identity carefully. A movement for one variation must not affect another. Convert compatible units only through the configured conversion data and approved precision.
7. Keep physical, reserved, damaged/unavailable and available-to-sell concepts distinct. Apply only the approved formula and state transitions from the PRD.
8. Verify the change with focused tests for normal, invalid, boundary, duplicate and concurrent cases where relevant. Test that movement history reconciles with resulting quantities.
9. Review the diff for unrelated changes. Report any unverified behavior or blocked decision instead of claiming completion.

# Boundaries
- Do not restate or redefine PRD stock formulas, stock states, feature scope or acceptance criteria.
- Do not decide founder questions listed in the PRD.
- Do not implement purchase, sale, order or payment lifecycle policy here; load `transaction-lifecycle` for those workflows and use this skill for their stock effects.
- Do not define COGS, weighted-average valuation or profit calculations; coordinate with `costing-financial-reporting`.
- Do not repeat the stack, general coding rules, permissions or Definition of Done from `AGENTS.md`.

# Done checklist
- [ ] Relevant PRD requirement and gate checked.
- [ ] No pending decision was silently treated as approved.
- [ ] Stock changes are traceable to a source movement.
- [ ] Related updates succeed or fail together.
- [ ] Duplicate and invalid operations are safely handled.
- [ ] Product variations and unit conversions are isolated and correct.
- [ ] Focused tests cover the changed behavior.
- [ ] Diff and remaining limitations are reported.

# Example
Task: Add a stock adjustment screen. Load this skill, inspect the approved adjustment rules, implement the server-side adjustment as a traceable movement, and test that an invalid adjustment cannot partially change stock.

# Skill Triggers
- Load `inventory-stock-lifecycle` manually for tasks involving products, inventory, stock quantities/states, reservations, stock movements, adjustments, units, conversions, or low-stock behavior.