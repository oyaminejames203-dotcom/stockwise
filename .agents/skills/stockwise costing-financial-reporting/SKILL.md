
---
name: costing-financial-reporting
description: Use When implementing or changing inventory valuation, purchase or production costing, cost of goods sold (COGS), revenue, discounts, customer or supplier balances, expenses, gross profit, operating profit, dashboard metrics, financial reports, monetary precision, or report reconciliation. Covers costing, finance, dashboard, reporting, and calculation modules in the existing app structure.
---

Load When: Manual. Load whenever a task changes a monetary calculation, inventory valuation, financial balance, dashboard metric, or report.
Skip When: The task has no costing, valuation, monetary-balance, financial-calculation or reporting effect. For transaction or stock work with one of these effects, load this skill alongside the owning lifecycle skill.

# Purpose
Keep Stockwise financial calculations consistent and traceable. This skill guides implementation and verification; it does not define or approve financial policy.

# Source of truth
Read `docs/PRD.md` §§4 D3, H2 and K, §5, §6, §8.7, §11, and applicable decisions and gates in §§12–13. Section 6 owns canonical financial definitions. Follow `AGENTS.md` for technical choices, data access, validation and testing.

# Instructions
1. Identify the exact metric or calculation being changed and locate its canonical PRD definition. Do not create a second definition in a feature module.
2. Check all related founder decisions and release gates before implementation. Cost basis, ancillary purchase costs, production costing, discount allocation, return-cost restoration, stock-adjustment valuation and rounding must not be guessed.
3. Trace the source records used by the calculation. Confirm eligibility, date boundaries, business ownership, status and correction/reversal treatment against the PRD.
4. Keep calculations in a shared, server-side domain/service layer where the existing architecture supports it. Avoid separate formulas in dashboards, reports and detail screens.
5. Use appropriate decimal arithmetic and the project's established persistence types. Do not introduce binary floating-point approximations for money. Keep quantity precision separate from currency precision.
6. Make missing or incomplete cost visible. Never convert unknown cost into zero or present an unqualified profit figure when the source data is incomplete.
7. Keep revenue, payments received, balances, inventory purchases, operating expenses and profit distinct. Use PRD definitions rather than inferring accounting terminology.
8. Reconcile calculated totals against their eligible source records. Apply the same filters and period boundaries consistently wherever the same metric appears.
9. Add tests using known examples, boundary values, zero/empty data, partial payments, discounts, returns, corrections, missing costs and rounding cases relevant to the change.
10. Inspect the diff for duplicated formulas or conflicting definitions. Report unresolved policies and checks not run.

# Boundaries
- Do not reproduce the PRD's financial definitions, formulas, or feature acceptance criteria.
- Do not invent a costing, discount, refund, valuation or rounding policy.
- Do not own transaction entry and lifecycle behavior; load `transaction-lifecycle` for the workflow and use this skill for its costing, balance and reporting effects.
- Do not own stock quantity and movement mechanics; load `inventory-stock-lifecycle` for stock changes and use this skill for their valuation effects.
- Do not repeat the stack, decimal policy assumptions, general coding standards or testing workflow from `AGENTS.md`.

# Done checklist
- [ ] Canonical PRD definition located and followed.
- [ ] Relevant founder decisions and gates checked.
- [ ] Calculation uses eligible, business-scoped source records.
- [ ] One shared calculation is used across relevant views.
- [ ] Decimal precision and rounding follow approved policy.
- [ ] Missing data is clearly represented, not silently zeroed.
- [ ] Totals reconcile with underlying records.
- [ ] Focused calculation and regression tests pass.
- [ ] Diff and unresolved items are reported.

# Example
Task: Fix the profit report. Load this skill, trace eligible completed sales, returns, inventory costs and operating expenses, reuse the PRD's canonical definitions, and test that missing product cost is reported as incomplete rather than zero.

# Skill Triggers
- Load `costing-financial-reporting` manually for inventory valuation, costing, COGS, financial balances, monetary calculations, dashboard metrics, or report work.
