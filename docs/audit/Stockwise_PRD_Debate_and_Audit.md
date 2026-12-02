## **Part 1 — Audit overview**

**Initial assessment: The PRD has a strong product foundation, but it is not yet development-ready as a complete specification.**

It does several things well:

- Defines a clear target market and product purpose.
- Supports different small-business categories through a common inventory system.
- Separates purchases, sales, orders, payments and operating expenses.
- Establishes stock movement history and historical transaction protection.
- Distinguishes revenue from payments received.
- Includes acceptance criteria for the functional modules.
- Identifies unresolved decisions rather than presenting every assumption as confirmed.

However, there are important gaps between having a requirement written down and having enough detail to implement it reliably.

**The five areas that need the most attention**

P0

**Inventory costing and profit accuracy**

Production costing, purchased-versus-produced inventory valuation and returned-product costs are unresolved. These directly affect COGS, stock value and profit.

P0

**Order payments, cancellations and refunds**

The PRD records advance payments and releases reservations on cancellation, but does not fully establish what happens to customer deposits and balances.

P0

**Stock integrity**

Damaged stock, stock adjustments, production, reservations and returns need a consistent inventory model. The current available-stock definition does not explicitly account for damaged or otherwise unavailable stock.

P1

**MVP scope and subscriptions**

The MVP includes a substantial number of modules, while premium pricing, plan limits and the payment provider remain undecided.

P1

**Real-world reliability**

Network recovery, backups, performance targets, account security and data correction policies need more testable requirements.

These are initial audit findings, not the final verdict.

## **Round 1 — Independent reviews**

### **Ada — Product Manager**

Concern: MVP focus

**Ada's assessment:**

"Stockwise solves a meaningful problem. Its strongest proposition is bringing inventory, purchasing, sales, customer payments, supplier obligations and expenses into one manageable system.

But I am concerned that we are trying to launch too many things at once."

**1. The product is trying to serve several operational needs simultaneously.**

The PRD includes production management, customer orders, reservations, returns, refunds, six reports, subscriptions, imports, exports, notifications, demo data and account deletion.

The scope explicitly lists these features as part of the MVP.&#x20;
Ada's challenge:

"Are all these features equally important to proving that Stockwise solves its main problem? I don't think so."

Her proposed classification:

| Feature group                     | Ada's initial position                                      |
| --------------------------------- | ----------------------------------------------------------- |
| Products and inventory            | Must-have                                                   |
| Purchases and suppliers           | Must-have                                                   |
| Sales and customers               | Must-have                                                   |
| Expenses                          | Must-have                                                   |
| Basic business dashboard          | Must-have                                                   |
| Stock movement history            | Must-have                                                   |
| Financial reporting               | Must-have, but start with essential reports                 |
| Production                        | Important; validate whether it belongs in the first release |
| Customer orders and reservations  | Important; validate the complexity against pilot needs      |
| CSV import                        | Important for adoption                                      |
| PDF export                        | Can wait                                                    |
| Premium subscriptions and billing | Can wait until willingness to pay is validated              |
| Demo business                     | Useful, but not a core blocker                              |
| Advanced notification behavior    | Can be simplified                                           |

**2. Success metrics need better definitions.**

The PRD proposes targets such as 95% inventory accuracy and 60% pilot retention.&#x20;
Ada asks:

"How are we measuring inventory accuracy? Are we checking every product, a sample of products, or just asking users whether the numbers look right?"

She also questions whether a business that records only one sale in a week should count as an active business.

**Problem → Why it matters → Recommended fix**

- Problem: Some metrics lack precise measurement methods.
- Why it matters: The team could declare the pilot successful without demonstrating actual product value.
- Recommended fix: Define the event, denominator, measurement period and data source for each metric.
- Updated requirement: Each pilot metric must specify its calculation, measurement method, cohort and success threshold.

**Ada's conclusion:**

"Keep Stockwise focused on helping a business owner maintain reliable records and understand business performance. Don't let subscription management and secondary features delay that."

### **Emeka — Skeptical Engineer**

Concern: Implementation ambiguity

**Emeka's assessment:**

"The PRD is more detailed than many early product specifications, but I still see areas where two developers could implement different behaviors and both claim they followed the document."

**1. Production costing is not sufficiently specified.**

The PRD says:

> "Users can enter total production cost or unit production cost."
But OQ-006 still asks whether production cost should be entered as total batch cost, unit cost or both.

Emeka's challenge:

"How do I implement the production cost field when the feature requirement permits both approaches, but the open question says the decision is unresolved? What happens if someone enters both?"

There is also OQ-007, which asks how produced stock and purchased stock should be valued when they share the same finished-product record.

**Problem → Why it matters → Recommended fix**

- Problem: Production cost input and stock valuation policy are not settled.
- Why it matters: Different implementations could produce different inventory values and profit figures.
- Recommended fix: Approve a production cost input model and define how it interacts with weighted average costing.
- Updated requirement: The system must use one approved production-cost entry method and one documented valuation policy for mixed inbound stock.

**2. Stock movements need a more complete state model.**

The PRD defines:

> "Available stock = Physical on-hand stock − Reserved stock."
But damaged returned items are described as unavailable stock. The formula does not say how those items are excluded from available stock.

Emeka asks:

"Are damaged items still included in physical on-hand stock? If yes, where are they represented? If not, what quantity is the system actually tracking?"

**3. The order lifecycle is incomplete.**

The PRD defines six statuses and prevents certain invalid transitions.&#x20;
However, it does not provide a complete transition matrix for every status, including what happens when a confirmed order is cancelled after processing has started.

**4. Network recovery is too vague.**

The PRD says:

> "Unsaved form data should be preserved where technically practical."
Emeka's response:

"'Where technically practical' is not an acceptance criterion. Either we define which forms preserve data and under what conditions, or we explicitly exclude that behavior."

**Emeka's conclusion:**

"The PRD is a useful implementation guide, but the inventory, costing, order lifecycle and recovery rules need to be tightened before developers build those modules."

### **Kemi — Small-Business Owner**

Concern: Daily usability

**Kemi's assessment:**

"I understand what Stockwise wants to do. My concern is how much work I have to do to keep it updated."

**1. Recording a sale could be too demanding.**

The sales journey asks the owner to select products, enter quantities, confirm prices, apply discounts, optionally select a customer, enter payment details and save.&#x20;
Kemi asks:

"If I have 20 customers waiting, am I expected to fill in all these details for every sale? What if someone buys three products and pays in cash? Can I record that quickly?"

The PRD needs to distinguish mandatory fields from optional fields and specify a genuinely short path for common transactions.

**2. Opening stock could become a major onboarding obstacle.**

The PRD supports opening stock and CSV import.&#x20;
Kemi asks:

"What if I have 200 products? Do I have to enter everything before I can use Stockwise? Can I start with a few products and add the rest later?"

The product should make gradual setup possible.

**3. The online-only decision needs stronger validation.**

The PRD explicitly excludes offline functionality.&#x20;
Kemi challenges this:

"If I lose internet while recording a sale, I need to know whether it saved. I cannot afford to record the same sale twice or assume I have stock that I don't have."

She does not automatically demand full offline support. She wants clear transaction confirmation, retry behavior and protection against duplicates.

**4. Financial reports must use language business owners understand.**

The PRD already distinguishes revenue from payments received. That is good.

But Kemi wants the interface to explain what figures mean rather than showing accounting terminology without context.

**Kemi's conclusion:**

"Stockwise should save me time, not give me another administrative job. The most common activities must be easy to complete on a phone."

### **David — Business Data & Trust Reviewer**

Concern: Financial integrity

**David's assessment:**

"This is the most important part of Stockwise. If the stock and financial numbers cannot be trusted, the product loses its central value."

**1. Weighted average costing is defined for purchases, but not the complete inventory lifecycle.**

The PRD defines:

> "New average cost = (Existing stock value + New purchase value) ÷ (Existing stock quantity + Purchased quantity)."
David asks:

"What is the cost of a finished product created through production? How does that cost enter the same inventory valuation system? What happens when a product is returned?"

The document acknowledges these unresolved issues in OQ-007 and OQ-008.&#x20;
**2. Revenue and refunds need a consistent reporting policy.**

The PRD defines net sales revenue as gross sales minus discounts and eligible returns, while refunds are recorded separately.&#x20;
David asks:

"Does a return reduce revenue when the return is accepted, when the refund is paid, or through another approved event? How do we prevent a return and refund from reducing revenue twice?"

**3. Stock adjustments need valuation rules.**

The PRD requires a reason for stock adjustments and prohibits negative results.&#x20;
But it does not fully specify how the value of lost, damaged or found stock affects inventory valuation and profit reporting.

**4. Historical corrections must be consistent across all modules.**

The PRD requires traceable edits and reversals, which is a strong foundation.&#x20;
But David wants the correction rules to cover stock, payment, customer balance, supplier balance and financial reports together.

**David's conclusion:**

"Do not display a profit number as if it is definitive when the system does not have enough cost information to calculate it reliably. Missing cost information must be visible."

## **Part 2 — Round 2: Cross-examination**

The reviewers now challenge one another. These are the main disagreements and their resolutions.

### **Debate 1: Is the MVP too large?**

**Ada:** "We need to reduce the MVP. Production, orders, subscriptions, six reports, exports and notifications are a lot to validate at once."

**Kemi:** "I disagree with removing production automatically. A bakery or handmade-products business needs to record what it produces. If Stockwise only tracks purchases and sales, it misses part of how those businesses operate."

**Emeka:** "Kemi is right about the use case, but production is not just a form. It changes two inventory records and affects valuation. We cannot build it safely without resolving its costing rules."

**David:** "And I will not support a production feature that updates finished stock without a reliable cost policy if Stockwise then uses that stock to calculate profit."

**Ada:** "Then the answer is not to remove production. It is to make its scope smaller and its rules clearer."

Resolution

- Keep basic manual production in the MVP because it supports an identified target segment.
- Do not introduce recipes or automated production costing.
- Resolve production cost and inventory valuation before enabling production-based profit reporting.
- Keep advanced subscription features and PDF exports out of the initial pilot unless they are necessary to validate the core product.

### **Debate 2: Should Stockwise support offline use?**

**Kemi:** "Small-business owners cannot always depend on stable internet. We should allow sales to be recorded offline."

**Emeka:** "That creates a much larger problem. Offline sales, purchases and reservations can conflict when the device reconnects. We would need synchronisation rules and conflict resolution."

**Ada:** "Offline support is not necessary to prove the product's initial value. But a poor network experience could stop adoption."

**David:** "I agree with keeping the MVP online-only, provided the app never tells the user a transaction succeeded when it did not."

Resolution

- Retain online-only operation for MVP.
- Make transaction confirmation dependent on successful server processing.
- Prevent duplicate transactions on retries.
- Preserve important form inputs after recoverable network failures where explicitly supported.
- Show a clear transaction status so users can check whether an attempted operation was saved.

### **Debate 3: Can Stockwise show profit if costs are missing?**

**Ada:** "Profit reporting is one of the main reasons someone would use Stockwise. We should not remove it."

**David:** "Agreed, but showing a number without sufficient cost information is worse than showing no number. It could lead a business owner to make a bad decision."

**Kemi:** "I still want to see how much I made. I don't want to discover that the app cannot calculate profit after I have entered all my sales."

**Emeka:** "Then the system needs to identify which sold products have reliable cost information and which do not. The report must have defined behavior when costs are missing."

**David:** "Exactly. We need a completeness rule. The app must not silently treat missing costs as zero."

Resolution

- Keep profit reporting in MVP.
- Define the exact COGS method for each inventory type.
- Track whether a sale has sufficient cost information.
- Clearly identify incomplete cost data.
- Do not present a complete-looking profit figure when material costs are missing or unresolved.
- Approve the treatment of opening stock, produced stock, returns and adjustments before releasing the affected calculations.

### **Debate 4: Should the MVP include subscriptions?**

**Ada:** "The product is freemium, but we have not validated willingness to pay. We should validate usage before spending time on billing."

**Emeka:** "The PRD requires a subscription payment provider to be integrated, but the provider is undecided. That is an implementation dependency."

**Kemi:** "I want the basic features to remain useful without paying. Don't make me pay just to record my sales."

**David:** "Subscription changes must not cause loss of access to existing business records."

**Ada:** "Then we can build the product around the freemium model without making paid billing a blocker for the closed pilot."

Resolution

- Keep the freemium business model.
- Keep core business operations available on the free plan.
- Defer paid subscription activation until pricing, limits and provider are approved.
- Ensure that subscription expiry never deletes or hides existing business records.
- Treat paid billing as a separate launch dependency, not a blocker to validating core inventory and sales workflows.

### **Debate 5: Does the stock formula cover every stock condition?**

**Emeka:** "The current formula is incomplete if damaged goods are counted as physical stock but cannot be sold."

**Kemi:** "I need to see the stock I physically have, including damaged items, because I may need to check them or dispose of them."

**David:** "We must distinguish physical quantity from sellable quantity. Otherwise, the stock report and valuation could be misleading."

**Ada:** "We can preserve a simple user experience while tracking those states separately."

Resolution

- Distinguish physical on-hand stock, reserved stock, damaged/unavailable stock and available-to-sell stock.
- Define how each movement changes those quantities.
- Make the inventory screen understandable without requiring users to learn accounting terminology.
- Ensure damaged stock cannot be sold or included in available stock.

### **Debate 6: Should every transaction be editable?**

**Kemi:** "People make mistakes. I need to correct an incorrect sale or purchase."

**David:** "Corrections are necessary, but silently changing old transactions can rewrite the business's history."

**Emeka:** "We need to distinguish correcting an open draft from correcting a completed transaction."

**Ada:** "The correction process should not be so complicated that users avoid fixing errors."

Resolution

- Allow straightforward editing before a transaction is completed.
- Require traceable corrections or reversals for completed transactions.
- Recalculate affected stock and financial records consistently.
- Show the user what will change before confirming a material correction.
- Retain the original transaction and its correction history.

## **Round 3 — Requirement-by-requirement debate**

The following are the significant issues that should change the PRD. I have grouped closely related issues to avoid repeating the same argument.

### **Issue 01 — Damaged stock and available stock**

**PRD quotation:**

> "Available stock = Physical on-hand stock − Reserved stock."
**Problem:** Damaged stock is described as unavailable, but the available-stock formula does not subtract damaged stock.

**Ada:** This affects the product's central promise: knowing what stock is actually available to sell.

**Emeka:** We need explicit quantity states and movement rules.

**Kemi:** I need to see damaged stock separately so I know what I have physically and what I can sell.

**David:** Damaged stock must not be included in sellable inventory valuation or profit calculations as though it were available stock.

**Resolution:** Introduce distinct physical, reserved, damaged/unavailable and available quantities.

**Updated requirement:**

> For each product or variation, Stockwise must distinguish physical on-hand quantity, reserved quantity, damaged/unavailable quantity and available-to-sell quantity. Available-to-sell quantity is calculated as physical on-hand quantity minus reserved quantity and damaged/unavailable quantity. The system must prevent sales and reservations from using quantities that are not available to sell. Stock movements must record transfers between these states.

**Priority:** P0.

### **Issue 02 — Production cost and mixed inventory costing**

**PRD quotation:**

> "Users can enter total production cost or unit production cost."
**Problem:** The input method and its relationship with weighted average costing are unresolved.

**Ada:** Production should remain a focused feature because it supports food and other manufacturing-style businesses.

**Emeka:** The application needs one unambiguous input model and a defined costing policy.

**Kemi:** I need to enter what a batch cost without calculating every ingredient's cost manually.

**David:** A produced item and a purchased item cannot be combined in valuation without a consistent method.

**Resolution:** Keep manual production costing, but make the founder approve the calculation and mixed-stock policy before development of production valuation.

**Updated requirement:**

> Each production entry must record the finished product, quantity produced, raw materials consumed, quantities consumed, production date and approved production cost input. The system must derive and retain a unit production cost from the approved input method. The inventory valuation policy must explicitly define how produced stock and purchased stock are combined when they share a product or variation. Profit reporting must not treat unresolved or missing production costs as zero.

**Priority:** P0.

**Founder decision required:** Approve total batch cost as the input, with the system deriving unit cost, and confirm how it combines with purchased inventory.

### **Issue 03 — Returns, refunds and revenue**

**PRD quotation:**

> "Net sales revenue = Gross sales minus discounts and eligible sales returns."
**Problem:** The PRD does not fully define when a return affects revenue or how a subsequent refund affects the same financial record.

**Ada:** Returns must be part of a usable sales workflow.

**Emeka:** We need to prevent the same return from being deducted twice.

**Kemi:** Sometimes I accept a returned item but refund the customer later. The system must let me track both events.

**David:** A return and a refund are different events. The revenue adjustment must not depend on whether the money has already been refunded.

**Resolution:** Separate the sales return from the cash refund. Define the revenue adjustment at the accepted return event, with the refund recorded as a separate payment outflow.

**Updated requirement:**

> An accepted eligible sales return must create a traceable sales adjustment against the original sale. The adjustment must reduce net sales revenue according to the returned quantity and original transaction value. A refund must be recorded separately against the eligible return or sale. Recording a refund must not reduce sales revenue a second time. Reports must distinguish sales returns, refunds paid and outstanding refund obligations.

**Priority:** P0.

**Founder decision required:** Confirm the proposed recognition point and treatment of partial returns, discounts and refund obligations.

### **Issue 04 — Stock adjustments and inventory valuation**

**PRD quotation:**

> "Users must provide a reason."
**Problem:** Reasons are required, but the effect of different adjustment types on stock value and profit is not sufficiently specified.

**Ada:** Adjustment is essential because real businesses experience missing, damaged and miscounted stock.

**Emeka:** A single positive or negative adjustment field is not enough to define all the possible inventory movements.

**Kemi:** I need simple reasons like damaged, missing, found or correction.

**David:** A stock quantity correction must not silently change COGS or profit without an explainable valuation treatment.

**Resolution:** Define adjustment types and their valuation treatment.

**Updated requirement:**

> Stock adjustments must identify whether the adjustment increases or decreases physical stock, changes damaged/unavailable stock, or corrects a previous recorded quantity. Each adjustment must include a reason, date, product or variation, quantity and applicable cost treatment. The system must preserve the previous quantity and record the resulting quantity. Financial reports must reflect the approved valuation treatment for each adjustment type.

**Priority:** P0.

### **Issue 05 — Customer deposits and cancelled orders**

**PRD quotation:**

> "Existing payments remain recorded."
**Problem:** Retaining payments is correct, but it does not explain whether a deposit is refunded, retained as customer credit or left as an outstanding obligation after cancellation.

**Ada:** The order workflow must be simple enough for businesses that take deposits.

**Emeka:** We need to know which balances change when the order is cancelled.

**Kemi:** If a customer pays a deposit and later cancels, I need to know exactly what I owe them or what I am allowed to retain.

**David:** The application must not treat a retained deposit as revenue from a completed sale without an approved policy.

**Resolution:** Keep the original payment record and require an explicit refund or credit decision.

**Updated requirement:**

> When an order with advance payments is cancelled, Stockwise must release its stock reservations and preserve all original payment records. The user must record whether the amount is refunded, retained as an approved customer credit, or remains subject to an unresolved obligation. The system must update customer balances and refund records according to that decision. Cancelled order deposits must not be counted as completed sales revenue.

**Priority:** P0.

**Founder decision required:** Approve the available deposit outcomes and the treatment of any retained cancellation fee.

### **Issue 06 — Order status transitions**

**PRD quotation:**

> "Orders support Pending, Confirmed, Processing, Ready, Completed and Cancelled statuses."
**Problem:** The PRD says valid transitions are enforced but does not define the complete transition rules.

**Ada:** The statuses should support the actual order workflow without unnecessary administration.

**Emeka:** I need a transition matrix, including whether cancellation is allowed from Processing or Ready.

**Kemi:** I don't want to update six statuses for a simple order if my business only needs to know whether it is being prepared or ready.

**David:** Each status change must preserve payment and reservation integrity.

**Resolution:** Define allowed transitions and make status changes simple. Do not force users to use every intermediate status.

**Updated requirement:**

> Stockwise must define permitted transitions between order statuses. Users may move an order directly to a later valid status when intermediate steps are not relevant. Each transition must preserve reservation and payment records. Completion must require the approved fulfilment conditions. Cancellation must release outstanding reservations and initiate the approved deposit treatment.

**Priority:** P1.

### **Issue 07 — Missing costs and misleading profit**

**PRD quotation:**

> "Figures use recorded costs and clearly identified costing assumptions."
**Problem:** The requirement does not explain what happens when a product has no reliable cost.

**Ada:** Profit is valuable, but a misleading number could destroy trust.

**Emeka:** The calculation needs a defined missing-cost state.

**Kemi:** I want to understand whether the profit number is complete.

**David:** Missing cost must never silently become zero.

**Resolution:** Introduce a completeness status for profit reporting.

**Updated requirement:**

> Stockwise must identify completed sales for which cost of goods sold cannot be reliably determined. Profit reports must display whether the selected reporting period has complete or incomplete cost information. When required cost information is missing, the system must show the affected records and must not present an unqualified net operating profit figure.

**Priority:** P0.

### **Issue 08 — Duplicate transactions and recovery**

**PRD quotation:**

> "Repeated submissions caused by network retries must not create duplicate financial transactions."
**Problem:** The desired outcome is stated, but transaction recovery and status-check behavior are not fully defined.

**Ada:** This is critical for user trust.

**Emeka:** Each create operation needs a defined retry and duplicate-prevention behavior.

**Kemi:** I need to know if my sale saved before I try again.

**David:** A duplicate sale can inflate revenue and reduce stock twice.

**Resolution:** Define a safe transaction submission and recovery workflow.

**Updated requirement:**

> Every transaction submission must have a unique operation reference. If the client loses connectivity or does not receive a response, Stockwise must allow the user to check the operation's status before resubmitting. A repeated submission with the same operation reference must not create another transaction or repeat its inventory and financial effects. The interface must distinguish successful, failed and still-pending submissions.

**Priority:** P0.

### **Issue 09 — MVP subscription dependency**

**PRD quotation:**

> "The selected provider is integrated."
**Problem:** The payment provider, premium pricing and free-plan limits are unresolved, yet payment processing is included in the MVP scope.

**Ada:** This should not delay validating core business operations.

**Emeka:** The payment provider is an implementation dependency, not a small detail.

**Kemi:** The free plan must remain useful for everyday business activities.

**David:** Subscription expiry must never destroy access to existing business records.

**Resolution:** Defer paid billing from the closed pilot, while preserving the freemium model.

**Updated requirement:**

> The closed pilot must support the approved free-plan core functionality without requiring paid subscription processing. Premium billing may be introduced after the provider, pricing, billing cycle, entitlements and payment recovery rules have been approved. Subscription expiry must not delete or make existing business records inaccessible.

**Priority:** P1 for pilot scope; P0 before paid subscription launch.

### **Issue 10 — Performance and security requirements**

**PRD quotation:**

> "Core application pages should become usable within 3 seconds under the agreed normal test network conditions."
**Problem:** "Normal test network conditions" are not defined. Security requirements also use broad expressions such as "secure authentication practices" without a complete acceptance policy.

**Ada:** We need realistic requirements, not arbitrary targets.

**Emeka:** Performance must be measured using a defined test environment and dataset.

**Kemi:** The application must work on ordinary mobile devices and slower connections, not only fast desktop internet.

**David:** Authentication, business isolation and data protection must be tested, not merely described.

**Resolution:** Define measurable test conditions and security acceptance checks before release.

**Updated requirement:**

> Performance targets must specify test device or browser class, network conditions, dataset size, measurement method and percentile or pass threshold. Security acceptance must include authenticated access, server-side business ownership enforcement, session expiration, protected password recovery, safe handling of secrets and tests that attempt cross-business record access.

**Priority:** P1.

### **Additional requirement findings**

### **Issue 11 — Unit conversion precision**

**PRD quotation:**

> "Rounding follows a documented precision policy."
**Problem:** The precision policy is not documented, and OQ-009 remains unresolved.

**Emeka:** Conversion factors, decimal quantities and rounding need explicit rules.

**Kemi:** I need to buy in cartons and sell individual pieces without stock becoming inaccurate.

**David:** Rounding errors can accumulate and affect both stock and valuation.

**Resolution and updated requirement:**

> Each product must have a consistent base unit. Supported conversions must use approved positive conversion factors. Stock quantities must retain sufficient internal precision, and display rounding must not alter stored quantities. The system must reject incompatible units and document how fractional quantities are handled for countable items.

**Priority:** P0.

### **Issue 12 — Purchases without a supplier**

**PRD quotation:**

> "Supplier can be selected or left unspecified where permitted."
**Problem:** The PRD does not define how supplier balances and purchase history work when a purchase is unpaid but has no supplier.

**Ada:** Allowing purchases without a supplier reduces friction for informal purchases.

**Emeka:** But we need a rule for associating any outstanding amount with a supplier.

**Kemi:** Sometimes I buy something from a market seller whose details I don't have.

**David:** The purchase must still be traceable, but Stockwise must not create an unidentified supplier debt that cannot be reconciled.

**Resolution and updated requirement:**

> A purchase may be recorded without a supplier when it is fully paid or when the user explicitly records it as an unassigned purchase. Any unpaid amount must be clearly identified as an unassigned payable and must not be included in a named supplier's balance. The user may associate the purchase with a supplier later through a traceable correction.

**Priority:** P1.

### **Issue 13 — CSV import and duplicate detection**

**PRD quotation:**

> "Duplicate products are flagged."
**Problem:** The PRD does not define what makes two products duplicates or whether a user can import only valid rows from a file containing errors.

**Emeka:** We need clear matching rules and an import outcome policy.

**Kemi:** I don't want to fix a whole spreadsheet because one row is wrong.

**David:** Importing duplicate stock quantities can distort inventory.

**Resolution and updated requirement:**

> Before import, Stockwise must validate each row and display the row number, field and reason for every error. Duplicate detection must use an approved matching policy. The user must review the import summary before confirmation. The system must clearly state whether the import is all-or-nothing or supports importing valid rows only. Retrying an import must not duplicate previously imported records.

**Priority:** P1.

### **Issue 14 — Account deletion and retention**

**PRD quotation:**

> "A confirmed request initiates the approved deletion workflow."
**Problem:** Account deletion is a Must Have feature, but the deletion and retention policy remains unresolved.

**David:** The product cannot promise deletion without knowing what must be retained and for how long.

**Emeka:** We need to know whether deletion is immediate, scheduled or reversible.

**Kemi:** I need to understand what happens to my business records before I confirm.

**Ada:** This should be a clear privacy and trust feature, not an undefined button.

**Resolution and updated requirement:**

> The deletion flow must explain which business records will be deleted, which records may be retained for legal or operational reasons, the expected completion period and whether the request can be cancelled. The system must not claim deletion is complete until the approved deletion process has finished.

**Priority:** P0 before public launch.

### **Issue 15 — Success metrics and pilot measurement**

**PRD quotation:**

> "Inventory accuracy | Sampled stock records matching physical counts | At least 95% | During pilot."
**Problem:** The metric lacks a sampling procedure, sample size, discrepancy tolerance and owner for the measurement.

**Ada:** A target without a measurement method is not a usable success metric.

**Emeka:** The team needs to know what data must be collected.

**Kemi:** A business owner should not have to count every product every day just to prove the app works.

**David:** We need to distinguish a physical stock discrepancy from an application calculation error.

**Resolution and updated requirement:**

> Each pilot metric must specify its formula, event definition, denominator, data source, measurement frequency and evaluation owner. Inventory accuracy must be measured by comparing a defined sample of physical stock counts with Stockwise's corresponding available and physical quantities, with discrepancies recorded by cause.

**Priority:** P1 before pilot evaluation.

### **Issue 16 — Mobile usability and common sales workflows**

**PRD quotation:**

> "Forms must fit smaller screens."
**Problem:** This is not sufficient to ensure that common business activities are practical on mobile devices.

**Kemi:** I need a fast way to record a sale. I should not have to navigate through a long form every time.

**Ada:** Speed of daily usage is part of the product's value.

**Emeka:** The acceptance criteria should define the common mobile workflow, not just the screen layout.

**David:** A simplified sale flow must still capture enough information for accurate inventory, revenue and payment records.

**Resolution and updated requirement:**

> The mobile sales workflow must allow a user to select multiple products or variations, enter quantities, review transaction totals, optionally associate a customer, record one or more payments and complete the sale. Required fields must be distinguished from optional fields. The flow must provide a clear confirmation and prevent duplicate submission.

**Priority:** P1.

## **Part 3 — Final scorecard**

| Framework area       | Assessment | Main problem                                                    | Required fix                                             |
| -------------------- | ---------- | --------------------------------------------------------------- | -------------------------------------------------------- |
| Problem              | Strong     | Problem is clear, but validation evidence is limited            | Validate with pilot businesses                           |
| Users                | Strong     | Personas are archetypes, not interviewed users                  | Test across the target business categories               |
| Product goals        | Weak       | Metrics lack complete measurement definitions                   | Define metric formulas and methods                       |
| MVP scope            | Weak       | Many modules compete for implementation capacity                | Prioritise the core pilot experience                     |
| Core features        | Partial    | Most features have completion criteria, but some are incomplete | Resolve ambiguous behaviors                              |
| Inventory logic      | Weak       | Damaged stock and adjustments are not fully modelled            | Define stock states and movement rules                   |
| Sales and purchases  | Partial    | Payment and correction workflows need more detail               | Define transaction lifecycle and balance behavior        |
| Expenses             | Partial    | Correction and financial reporting effects need more precision  | Define adjustment and void policies                      |
| Financial reporting  | Weak       | Costing, returns and missing-cost behavior are unresolved       | Approve complete calculation policies                    |
| Data accuracy        | Weak       | Some corrections and duplicate cases lack complete rules        | Define transaction integrity and audit behavior          |
| User experience      | Partial    | Mobile and high-volume workflows lack measurable requirements   | Define common mobile tasks and test them                 |
| Reliability          | Weak       | Recovery and backup expectations are incomplete                 | Define retry, recovery and backup criteria               |
| Privacy and security | Partial    | Core principles exist, but some policies remain unresolved      | Define authentication, retention and security acceptance |
| Success metrics      | Weak       | Proposed targets are not fully operationalised                  | Define measurement and pilot evaluation                  |

## **Part 4 — Reliability scorecard**

| Reliability rule                | Result  | Reason                                                                  | Required fix                                  |
| ------------------------------- | ------- | ----------------------------------------------------------------------- | --------------------------------------------- |
| Undefined assumptions           | FAIL    | Important costing, return and cancellation policies remain open         | Resolve P0 decisions                          |
| Calculation logic               | FAIL    | Mixed inventory costing and return treatment are incomplete             | Define formulas and event timing              |
| Done-when criteria              | PARTIAL | Most features have criteria, but some are not sufficiently testable     | Tighten affected feature criteria             |
| Error handling                  | PARTIAL | Several errors are covered, but recovery and retry behavior need detail | Define operation status and recovery          |
| Edge cases                      | PARTIAL | 35 cases exist, but some financial and inventory situations are missing | Expand affected cases                         |
| Financial accuracy              | FAIL    | Missing-cost and adjustment valuation behavior is unresolved            | Approve complete costing policy               |
| Metric definitions              | FAIL    | Pilot targets lack complete measurement methods                         | Define metric specifications                  |
| MVP complexity                  | PARTIAL | Core features are mixed with secondary launch capabilities              | Separate pilot from paid/public launch        |
| Mobile and network practicality | PARTIAL | Online-only is clear, but the experience is insufficiently specified    | Define mobile and network acceptance tests    |
| Developer clarity               | FAIL    | Important behaviors still require developer assumptions                 | Approve P0 requirements before implementation |

## **Part 5 — Ranked fix list**

### **P0 — Critical**

These must be resolved before implementing the affected functionality.

| Rank  | Problem                                                             | Required change                                                    | Affected sections                                  |
| ----- | ------------------------------------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------- |
| P0-01 | Damaged stock is not fully represented in the available-stock model | Define physical, reserved, damaged and available quantities        | Inventory rules, stock movements, inventory report |
| P0-02 | Production and purchased stock valuation are unresolved             | Approve production cost input and mixed-stock valuation            | Production, purchases, profit report               |
| P0-03 | Return and refund effects could be counted twice                    | Define revenue adjustment and refund treatment separately          | Returns, refunds, sales report                     |
| P0-04 | Stock adjustments lack complete valuation rules                     | Define adjustment types and their financial effects                | Stock adjustments, inventory valuation             |
| P0-05 | Cancelled order deposits lack a final policy                        | Define refund, customer credit and outstanding obligation behavior | Orders, payments, customer balances                |
| P0-06 | Missing product costs could produce misleading profit               | Add cost completeness checks and report warnings                   | Profit report, COGS                                |
| P0-07 | Unit precision and rounding are unresolved                          | Define base units, supported precision and rounding rules          | Units, conversions, inventory                      |
| P0-08 | Account deletion policy is unresolved                               | Approve deletion, retention and reversal periods                   | Account management, privacy                        |

### **P1 — High**

| Rank  | Problem                                                  | Required change                                                 | Affected sections                       |
| ----- | -------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------- |
| P1-01 | MVP includes too many secondary launch features          | Separate closed-pilot scope from paid/public launch scope       | Scope, subscriptions, exports           |
| P1-02 | Order statuses lack a full transition policy             | Define permitted transitions and cancellation rules             | Orders                                  |
| P1-03 | Network retries and transaction status are incomplete    | Define unique operation references and retry behavior           | Reliability, sales, purchases, payments |
| P1-04 | Supplier-less purchases can create unclear balances      | Define unassigned payable treatment                             | Purchases, suppliers                    |
| P1-05 | CSV duplicate and partial import behavior is unclear     | Define matching and import completion policy                    | CSV import                              |
| P1-06 | Mobile workflows are not sufficiently testable           | Define practical mobile sales and inventory tasks               | UX, responsive design                   |
| P1-07 | Pilot metrics lack complete definitions                  | Define formulas, cohorts, sample methods and measurement owners | Success metrics                         |
| P1-08 | Performance test conditions are undefined                | Define devices, browsers, network and dataset sizes             | NFRs                                    |
| P1-09 | Backup and recovery expectations lack measurable targets | Define backup frequency, recovery process and verification      | Reliability                             |
| P1-10 | Authentication and session policies remain open          | Approve verification and expiration rules                       | Authentication, security                |

### **P2 — Medium**

- Define product uniqueness and duplicate matching.
- Define category deletion and reassignment behavior.
- Define expense correction and void behavior.
- Define reporting period boundaries consistently.
- Define which data can be exported on the free plan.
- Define how archived products appear in historical reports.
- Define handling of partially completed imports and interrupted exports.
- Define how missing supplier or customer information is shown in reports.

### **P3 — Low**

- Improve report presentation and optional dashboard refinements.
- Add additional notification preferences after validating notification usefulness.
- Consider advanced exports and other convenience features after the pilot.

## **Part 6 — Final verdict**

NOT READY TO BUILD

# **Stockwise PRD v1.0**

**The product direction is ready. The complete implementation specification is not.**

The main problem is not the absence of features. It is that some of the most important features can currently be implemented in different ways, producing different stock balances and financial results.

### **Minimum requirements before development**

I would not start implementing these affected modules until the following are resolved:

1. **Inventory:** Finalise the treatment of damaged, reserved and available stock.
2. **Costing:** Approve how production costs and purchased stock combine in inventory valuation.
3. **Returns:** Define how accepted returns affect revenue, COGS and stock value, separately from refunds.
4. **Adjustments:** Define how missing, damaged, found and corrected stock affect inventory value.
5. **Orders:** Approve the handling of deposits when orders are cancelled.
6. **Profit reports:** Define what the system does when required product costs are missing.
7. **Units:** Approve quantity precision and rounding.
8. **Security and privacy:** Finalise account verification, session and deletion policies before public release.

Other modules can be developed in parallel once their own acceptance criteria are sufficiently defined.

**My recommendation:** Do not abandon the current product direction or restart the PRD. Version 1.0 is a solid foundation. Version 0.2 should tighten the business rules, reduce pilot complexity and make the financial calculations trustworthy.
