# Stockwise Skills Debate

## 1. Ada challenges Emeka: Should transaction tasks always load the inventory skill?

**Exact line under challenge:**

> "Skip When: The task is limited to purchase/sale/order/payment
> workflows..."

**Ada --- Product Manager**

A purchase, sale or order is already covered by the transaction skill.
We should not force agents to load unrelated skills for every
transaction.

**Emeka --- Skeptical Engineer**

That is only true when the transaction has no stock effect. A purchase
increases physical stock. A sale deducts stock. An order reservation
changes available stock. If the agent loads only the transaction skill,
it may implement the transaction without properly following the
inventory rules.

**Kemi --- Context Engineer**

Both arguments have merit. We should not load every skill for every
transaction. But the skip condition must distinguish a transaction with
no inventory effect from one that changes stock.

**Aisha --- Security and Trust Reviewer**

The stock update also needs to remain consistent with the transaction
record. A partial update could corrupt the business's records.

**Final decision**

Load both skills when a transaction changes stock. Keep transaction
lifecycle ownership in `transaction-lifecycle` and stock-state ownership
in `inventory-stock-lifecycle`.

## 2. Ada challenges Kemi: Should costing be loaded for every transaction?

**Exact line under challenge:**

> "Skip When: The task only records a transaction without changing its
> calculation/reporting behavior, or concerns stock mechanics..."

**Ada --- Product Manager**

We should not load costing for every transaction. Some transaction work
does not change calculations.

**Emeka --- Skeptical Engineer**

But a payment changes an outstanding balance. A purchase changes
inventory valuation. A return may affect COGS. Some stock adjustments
affect valuation.

**Kemi --- Context Engineer**

The skill should load only when the task changes a financial value or
calculation. We should not make every inventory task load costing.

**Final decision**

The corrected skip condition now asks whether the task has a costing,
valuation, monetary-balance or reporting effect. If it does, costing
loads alongside the skill that owns the transaction or stock workflow.

## 3. Aisha challenges Emeka: Should CSV uploads have a file-size limit?

**Exact lines under challenge:**

> "Validate file type/size according to existing approved limits..."

> "Test valid, invalid, duplicate, empty, large-enough, interrupted and
> repeated-file cases..."

**Aisha --- Security and Trust Reviewer**

Unrestricted uploads can create security and resource risks. File
validation must be deliberate.

**Emeka --- Skeptical Engineer**

Agreed, but the PRD and AGENTS.md do not define a specific upload-size
limit. I cannot invent one and pretend it is approved.

**Ada --- Product Manager**

The skill must not turn a technical preference into a product decision.

**Kemi --- Context Engineer**

The phrase "large-enough" also does not tell an agent what to test.

**Final decision**

The corrected skill says to enforce existing approved or configured
limits. If a limit is required but missing, ask before choosing one.
Test the configured size boundary only when one exists.

## 4. Kemi challenges the README: Can the trigger block be pasted into AGENTS.md?

**Exact line under challenge:**

> "Paste SKILL_TRIGGERS_FOR_AGENTS.md into the appropriate section of
> the project AGENTS.md after reviewing it."

**Kemi --- Context Engineer**

The README makes the integration sound like a normal installation step.

**Aisha --- Security and Trust Reviewer**

But AGENTS.md controls agent permissions. Its own instructions say
approval is required before modifying it. The README must not encourage
bypassing that permission.

**Emeka --- Skeptical Engineer**

We can provide the complete trigger block without modifying AGENTS.md.

**Final decision**

The README now explicitly requires founder approval before the trigger
block is added. No changes were made to AGENTS.md.

## 5. Chidi challenges the language

**Exact phrases challenged:**

> "tenant or business-scoped data access"

> "Make related writes atomic..."

> "Use a reliable operation identity..."

**Chidi --- Plain-language Reviewer**

The technical meaning is valid, but some of these phrases can be
explained more directly. The agent should not need complicated wording
to understand the instruction.

**Emeka --- Skeptical Engineer**

We must preserve technical accuracy. We cannot remove the meaning of
database transactions or duplicate prevention.

**Kemi --- Context Engineer**

We can express the same requirement in plain language without adding
much context.

**Final decision**

The revised skills use clearer wording, such as:

-   "Business-scoped data access" instead of "tenant or business-scoped
    data access".
-   "All related changes succeed together or none are saved" instead of
    relying on "atomic".
-   "A stable import ID or another approved duplicate-prevention method"
    instead of "operation identity".
