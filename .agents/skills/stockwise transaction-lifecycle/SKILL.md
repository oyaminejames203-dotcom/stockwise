
---
name: transaction-lifecycle
description: Use When implementing or changing business transactions such as purchases, supplier records and payments, sales, customer records and payments, customer orders, order status changes, production entries, expenses, returns, refunds, cancellations, reversals, or transaction history. Covers the existing purchasing, sales, orders, payments, production, expenses, returns, and transaction modules.
---

Load When: Manual. Load for tasks that create, update, complete, cancel, correct, or reverse a business transaction or its payment records.
Skip When: The task is limited to stock catalogue/state mechanics, financial report calculations, authentication, CSV file handling, or presentation-only UI.

# Purpose
Give the agent a consistent method for implementing Stockwise transaction workflows without duplicating product rules. Product behavior remains defined by `docs/PRD.md`.

# Source of truth
Read the relevant PRD module and its business rules before coding: §§4 D–I, §5.2–5.7, §6, §8.2–8.3, §11, plus applicable open questions and gates in §§12–13. Follow `AGENTS.md` for engineering workflow, transaction safety, permissions and testing.

# Instructions
1. Identify the transaction type, its lifecycle entry point, permitted actions, linked records and the PRD Done When condition. Inspect existing code and tests first.
2. Check the PRD for unresolved decisions that block the workflow. Stop and ask the founder when the required policy is unapproved; do not invent a status transition, deposit outcome, refund rule, payment allocation or production-cost method.
3. Map all records affected by the action before implementation. Consider the transaction record, its lines, payment entries, customer/supplier balance, stock movement, activity history and reporting impact as applicable.
4. Keep the workflow in server-side application logic. Validate all submitted values at the server boundary and reject invalid state transitions before writing.
5. Use one database transaction so all related changes succeed together or none are saved. A failed operation must not leave only some of its related effects saved.
6. Protect against repeated submissions and retries. Check the existing operation/transaction before applying effects again; do not rely only on disabling a UI button.
7. Preserve original transaction facts. Corrections, cancellations, reversals, returns and refunds must remain traceable and must not silently rewrite or erase completed history.
8. Coordinate stock effects with `inventory-stock-lifecycle`. Do not implement a competing stock-state or movement policy inside this skill.
9. Coordinate costing, balances and report effects with `costing-financial-reporting`. Do not create new financial definitions or calculate report metrics independently.
10. Test successful, rejected, partially paid, repeated, corrected and failure-path behavior as relevant. Confirm all linked records reconcile after the operation.
11. Inspect the final diff and report tests, blockers and any behavior not verified.

# Boundaries
- Do not copy transaction requirements, statuses, formulas or acceptance criteria out of the PRD.
- Do not resolve founder decisions or release gates.
- Do not own stock-state mechanics; refer to `inventory-stock-lifecycle`.
- Do not own canonical financial calculations; refer to `costing-financial-reporting`.
- Do not repeat `AGENTS.md` instructions for stack, general transaction integrity, permissions, testing or reporting.

# Done checklist
- [ ] Correct PRD workflow and decision status checked.
- [ ] All affected records and side effects identified.
- [ ] Server-side validation rejects invalid actions.
- [ ] All related changes succeed together or none are saved.
- [ ] Retries cannot duplicate transaction effects.
- [ ] History and corrections remain traceable.
- [ ] Stock and financial effects use their owning domain guidance.
- [ ] Focused success, failure and duplicate tests pass.
- [ ] Diff, blockers and verification status reported.

# Example
Task: Add partial customer payment recording. Load this skill, inspect the approved payment rules, save the payment and updated balance consistently, and test that submitting the same payment twice does not duplicate it.

# Skill Triggers
- Load `transaction-lifecycle` manually for purchase, sale, order, payment, production, expense, return, refund, cancellation, reversal, or transaction-history work.
