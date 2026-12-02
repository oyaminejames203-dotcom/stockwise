# STOCKWISE

## Product Requirements Document (PRD) v0.2

**Document status:** Harmonised revised audit draft --- founder decisions still required\
**Product version:** MVP v1.0\
**Document version:** 0.2\
**Date:** 27 November 2026\
**Product owner:** To be confirmed\
**Initial market:** Nigeria\
**Primary currency:** Nigerian Naira (NGN)\
**Platform:** Responsive web application\
**Initial validation:** Closed pilot with 20--50 businesses

> **Document authority:** This document revises the original Stockwise
> PRD v1.0 after a four-perspective audit. It is the source of truth for
> product purpose, users, scope, requirements, business rules and
> acceptance criteria. Confirmed decisions are preserved. New
> recommendations that require founder approval are explicitly labelled.
> An unresolved decision must not be silently treated as an approved
> product rule. Technical environment and coding-agent behaviour are
> maintained in `AGENTS.md`.
>
> **Decision-status rules:** Requirements not marked as proposed or
> approval-dependent are the current product baseline. Statements
> marked **Founder decision required**, **Proposed**, or **Recommended**,
> and assumptions listed for validation, are not approved decisions.
> Open Questions and Release Gates identify decisions that block the
> affected implementation or release. Record founder approval before
> treating a pending proposal as binding.

------------------------------------------------------------------------

# 1. Product Snapshot

## 1.1 Product description

Stockwise is an inventory and business management application for small
product-based businesses in Nigeria. It helps business owners organise
products and stock, record purchases and sales, manage customer orders,
monitor expenses and understand recorded business performance.

Stockwise replaces fragmented methods such as notebooks, spreadsheets,
WhatsApp messages and manual calculations with one organised business
workspace.

## 1.2 Product vision

Help small business owners maintain reliable business records and
understand what they own, sell, spend and are owed without adopting
complicated enterprise software.

## 1.3 Product positioning

A practical business management tool for small product-based businesses
that need connected inventory, purchasing, sales, order, payment,
expense and reporting workflows.

Stockwise is not a complete accounting application, enterprise resource
planning system, e-commerce storefront or tax filing product.

## 1.4 Target market and business categories

Initial market: Nigeria.

Primary business categories:

-   Food and pastry businesses.
-   Fashion vendors.
-   Cosmetics and skincare sellers.
-   Small retail shops.
-   Handmade product, gift and other product-based businesses.

The product must use one common inventory and transaction model.
Business categories must not create separate applications or
incompatible stock systems.

Relish Oasis is a practical reference case for raw materials, packaging,
finished products, production and customer orders. Stockwise must not be
designed exclusively for bakeries.

## 1.5 Product principles

1.  **Simplicity:** Common business tasks should require as few steps as
    practical.
2.  **Accuracy:** Stock and financial figures must be derived from
    traceable records.
3.  **Flexibility:** Different business categories use a common system
    with configurable products, units and variations.
4.  **Transparency:** Users can understand how stock and financial
    figures are calculated.
5.  **Accessibility:** The responsive web application supports desktop,
    tablet and mobile browsers.
6.  **Data ownership:** Business owners can access and export eligible
    business records.
7.  **Traceability:** Completed transaction changes must not silently
    rewrite history.
8.  **Cost discipline:** The pilot must avoid infrastructure and
    third-party services that are not required to validate the product.

## 1.6 Product goals

-   Help business owners maintain organised inventory records.
-   Make purchases, sales, stock movements and adjustments traceable.
-   Simplify daily sales and expense recording.
-   Track customer and supplier balances.
-   Provide understandable sales, inventory and operational profit
    information.
-   Reduce dependence on disconnected manual management methods.
-   Validate usefulness across different small-business categories.

## 1.7 Success metrics

The following are proposed pilot targets carried forward from v1.0. They
are targets, not established baselines. Measurement definitions below
must be implemented before the pilot begins.

  ---------------------------------------------------------------------------
  Metric           Definition                Proposed target Measurement
                                                             period
  ---------------- ------------------- --------------------- ----------------
  Onboarding       Pilot businesses                     ≥80% First 30 days
  completion       that save a                               
                   business profile                          
                   divided by pilot                          
                   businesses that                           
                   begin registration                        

  First product    Onboarded                            ≥80% First 7 days
  created          businesses that                           after onboarding
                   create at least one                       
                   product                                   

  First            Onboarded                            ≥70% First 7 days
  transaction      businesses that                           after onboarding
                   save at least one                         
                   purchase or                               
                   completed sale                            

  Weekly active    Businesses                           ≥60% Weekly
  businesses       completing at least                       
                   one meaningful                            
                   action: product,                          
                   purchase, sale,                           
                   order, expense,                           
                   production or stock                       
                   adjustment                                

  Inventory        Sampled                              ≥95% During pilot
  accuracy         product/variation                         
                   counts matching the                       
                   corresponding                             
                   Stockwise physical                        
                   quantity, using an                        
                   agreed counting                           
                   procedure                                 

  Transaction save Successfully saved                   ≥99% Monthly
  success          valid transaction                         
                   operations divided                        
                   by valid                                  
                   transaction                               
                   operations                                
                   submitted                                 

  Core feature     Active businesses                    ≥70% Monthly
  adoption         that use inventory                        
                   and sales                                 
                   functionality                             
                   during the                                
                   measurement month                         

  User             Pilot respondents                    ≥80% End of pilot
  satisfaction     rating their                              
                   overall experience                        
                   positively under a                        
                   documented survey                         
                   method                                    

  Pilot retention  Pilot businesses                     ≥60% 30--60 days
                   completing a                              
                   meaningful action                         
                   during the final                          
                   evaluation period                         
                   divided by eligible                       
                   pilot businesses                          
  ---------------------------------------------------------------------------

**Measurement requirements:**

-   Record the business cohort and date the business became eligible for
    each metric.
-   Define exclusions before measuring results.
-   Do not count demo activity as real business activity.
-   Inventory accuracy must be based on physical counts, not user
    opinion alone.
-   Record the sample size, product types, count date and discrepancy
    for each inventory check.
-   Review the proposed targets after the pilot; do not change them
    retrospectively to make results appear successful.

------------------------------------------------------------------------

# 2. Users

## 2.1 Primary users

Small business owners in Nigeria who sell physical products and need a
central place to manage stock, purchases, sales, expenses, customer
orders and business performance.

The MVP supports one owner account associated with one business. Staff
accounts and role-based access are out of scope.

## 2.2 User characteristics and constraints

Users may:

-   Have limited experience with business software.
-   Use an affordable Android phone as their primary device.
-   Sell in a physical shop, from home, online or through WhatsApp.
-   Manage many products, product variations and categories.
-   Have limited time for administration.
-   Use slow or intermittent internet.
-   Need plain-language financial explanations.
-   Maintain incomplete historical records when first joining Stockwise.

These are user hypotheses to validate during the pilot.

## 2.3 User archetypes

### Bakery or food business owner

Needs raw-material, packaging and finished-product stock, manual
production entries, purchases, orders and sales.

### Fashion vendor

Needs variations such as sizes and colours, each with independently
tracked stock and selling prices.

### Cosmetics seller

Needs product sizes and variations, supplier purchases, payment tracking
and stock visibility.

### Small retail owner

Needs fast multi-item sales, product search, stock updates, low-stock
visibility and daily sales review.

These are planning archetypes, not claims about completed user
interviews.

## 2.4 Primary user needs

1.  Create and organise products.
2.  Know physical, reserved and available stock.
3.  Record purchases and sales without unnecessary steps.
4.  Track customer and supplier balances.
5.  Record operating expenses.
6.  Review stock movements and correct mistakes traceably.
7.  Understand sales and operational profit estimates.
8.  Use the application on mobile devices.
9.  Export eligible records.

## 2.5 Core user journeys

### Journey A --- Register and set up a business

1.  User registers with email/password or Google.
2.  User completes any required email verification.
3.  User creates one business profile.
4.  User selects a business category or Other.
5.  NGN is selected as the business currency.
6.  User reaches the dashboard and onboarding checklist.
7.  User may add products individually or import inventory.

**Expected outcome:** One authenticated owner account and one business
workspace.

### Journey B --- Add opening inventory

1.  User creates a product or variation.
2.  User selects inventory type, category and unit.
3.  User enters opening physical quantity and estimated cost where
    available.
4.  User sets a minimum stock threshold if needed.
5.  User reviews and saves the opening stock.
6.  Stockwise records a distinct opening movement.

**Expected outcome:** Product and opening quantity appear in inventory.
Opening stock is not fabricated as a purchase or sale.

### Journey C --- Record a purchase

1.  User creates a purchase.
2.  User optionally selects a supplier.
3.  User adds one or more products/variations.
4.  User enters quantities and purchase prices.
5.  User records purchase date and payment entries.
6.  User saves the purchase.
7.  Stockwise updates stock, costing and supplier balance as applicable.

**Expected outcome:** One purchase record, its stock movements and its
payment history are linked.

### Journey D --- Record a sale

1.  User creates a sale.
2.  User adds one or more products/variations.
3.  User enters quantities and confirms or overrides transaction prices.
4.  User applies optional line or sale discounts.
5.  User optionally selects a customer.
6.  User records one or more payment entries.
7.  User reviews the total and saves the sale.
8.  Stockwise validates available stock, records the sale, deducts stock
    and updates balances.

**Expected outcome:** One completed sale and linked stock and payment
records.

### Journey E --- Manage a customer order

1.  User creates an order and selects a customer.
2.  User adds products, quantities and agreed prices.
3.  User saves it as Pending.
4.  When ready, user confirms the order.
5.  Stockwise checks and reserves available stock.
6.  User may update status and record advance payments.
7.  User completes the order when all required quantities are fulfilled.
8.  Stockwise creates or links the completed sale and converts reserved
    stock into a completed deduction.

**Expected outcome:** The order remains distinct from a completed sale
until completion.

### Journey F --- Record production

1.  User selects a finished product.
2.  User enters quantity produced.
3.  User selects raw materials consumed and their quantities.
4.  User enters production cost using the approved cost input policy.
5.  User saves the production entry.
6.  Stockwise validates material availability and records material
    consumption and finished-product output together.

**Expected outcome:** Raw materials decrease, finished goods increase
and the production record remains traceable.

### Journey G --- Review business performance

1.  User opens the dashboard.
2.  User reviews sales, expenses, balances and stock status.
3.  User opens a report.
4.  User selects a reporting period.
5.  User reviews the figures and their definitions.
6.  User exports eligible records if the plan permits.

**Expected outcome:** User can understand the recorded activity and
identify incomplete or unavailable financial information.

------------------------------------------------------------------------

# 3. MVP Scope

## 3.1 Closed-pilot core scope

The closed pilot should prioritise the following connected capabilities:

1.  Registration, login, password recovery and logout.
2.  One business profile per account.
3.  Product and variation management.
4.  Inventory types, categories and units.
5.  Opening inventory.
6.  Purchases and supplier records.
7.  Sales and customer records.
8.  Multiple payment entries and partial payments.
9.  Customer and supplier balances.
10. Manual operating expense recording.
11. Stock adjustments and stock movement history.
12. Basic customer orders and stock reservations, after lifecycle rules
    are approved.
13. Manual production entries, after costing rules are approved.
14. Returns and refunds, after their financial rules are approved.
15. Dashboard and essential reports.
16. In-app low-stock notifications.
17. Responsive mobile, tablet and desktop experience.
18. Data isolation and reliable transaction processing.
19. CSV inventory import, after import behavior is approved.
20. CSV export, only if its inclusion in the closed pilot is approved (see OQ-023 and Gate F).
21. Demo data isolated from real business records.

## 3.2 Defer from the initial closed pilot unless separately approved

-   Paid subscription checkout and recurring billing.
-   Final premium pricing and plan enforcement.
-   PDF export.
-   Advanced export entitlements.
-   Advanced notification preferences.
-   Account deletion and retention workflow, proposed for deferral from the closed pilot pending founder confirmation (see OQ-025); the approved policy must be in place before public launch.
-   AI assistant or AI-generated business insights.
-   Recipe-based production and automated ingredient consumption.
-   Batch and expiry-date tracking.
-   Multiple businesses per account.
-   Staff accounts and role permissions.
-   Offline transaction creation and synchronization.
-   SMS, email and WhatsApp notifications.
-   Automated recurring expenses.
-   Multi-currency support.
-   Custom dashboard widgets.
-   Advanced accounting, tax filing and payroll.
-   E-commerce storefront and payment collection integrations.
-   Delivery logistics integration.
-   Supplier marketplace and customer marketing automation.

The product remains freemium. Deferring paid billing from the closed
pilot does not remove the business model; it separates core product
validation from monetisation implementation.

## 3.3 Out of scope

AI is excluded from MVP. Stockwise must use deterministic application
logic for inventory, payment and financial calculations.


------------------------------------------------------------------------

# 4. Functional Requirements

Each requirement below is intended to be testable. Items marked
**Founder decision required** must not be implemented using an
unapproved assumption.

## Module A --- Authentication and account management

### A1. Email registration

-   User can register with a valid email and password.
-   Required fields and password policy are validated.
-   Duplicate account registration is rejected safely.
-   Successful registration creates one account.
-   User receives clear confirmation and next-step guidance.

**Done when:** Valid registration creates one account; invalid and
duplicate submissions create no duplicate account and display actionable
feedback.

### A2. Google sign-in

-   User can register or log in using the supported Google
    authentication flow.
-   Account linking must not grant access to an account without verified
    ownership.
-   Failed or cancelled authentication returns the user to a safe
    screen.

**Done when:** New and returning users reach the correct account, and
unauthorised account linking is rejected.

### A3. Login and logout

-   Valid credentials grant access to the user's business.
-   Invalid credentials are rejected without revealing unnecessary
    account information.
-   Logout invalidates the active session.
-   Protected routes require authentication.

**Done when:** Logged-out or expired sessions cannot access protected
business data.

### A4. Password recovery

-   User can request an email-based password reset.
-   Reset links are time-limited and single-use.
-   Invalid or expired links are rejected.
-   Successful reset allows login with the new password.

**Done when:** The old password no longer authenticates after a
successful reset, and reset links cannot be reused.

### A5. Email verification and session policy

**Founder decision required:** Confirm whether verified email is
required before business operations and approve idle and absolute
session expiration periods.

**Proposed default requiring approval:** Require verified email before
business operations; use secure sessions with documented idle and
absolute expiry.

**Done when:** The approved policy is implemented and tests cover
unverified users, expired sessions, logout and password reset.

### A6. Account deletion

-   User can find account deletion settings.
-   The system explains consequences, retained records and expected
    completion time.
-   Explicit confirmation is required.
-   The system must not report deletion complete until the approved
    process finishes.
-   Any legally retained records must follow the approved retention
    policy.

**Founder decision required:** Approve grace period, retention
requirements and cancellation window.

**Done when:** Deletion and retention behavior matches the approved
policy and no business records remain accessible through the deleted
account.

## Module B --- Business onboarding

### B1. Business profile

-   Business name is required.
-   Business category is selected from predefined options or Other.
-   Description, phone, address and logo are optional.
-   Currency is NGN.
-   One business is associated with one owner account.

**Done when:** A valid profile is saved and associated with the
authenticated owner; a second business cannot be created under the MVP
account model.

### B2. Onboarding checklist

-   Checklist includes business setup, first product and opening stock.
-   Progress persists between sessions.
-   User can access other application sections without completing every
    checklist item.

**Done when:** Completed steps remain complete after logout and login.

### B3. Demo business

-   Demo records are clearly identified as sample data.
-   Demo inventory, sales and expenses are isolated from real business
    data.
-   Demo activity never affects actual reports or balances.

**Done when:** Demo records cannot be queried or included in the real
business workspace.

## Module C --- Product and inventory management

### C1. Product creation

Required: product name, inventory type and measurement unit.

Supported inventory types: - Raw materials. - Finished products. -
Packaging and supplies.

Optional/applicable fields: category, cost, selling price, opening
quantity, estimated opening cost and minimum stock threshold.

**Done when:** A valid product is created for the correct business;
invalid negative quantities and prices are rejected.

### C2. Product editing

-   Users can update permitted product details.
-   Changing the current selling price does not rewrite historical sales
    prices.
-   Changes to historical cost records must follow an authorised
    correction process.
-   Relevant changes are traceable.

**Done when:** Historical transactions retain their original transaction
values after product details change.

### C3. Variations

-   Products may have variations such as size, colour or volume.
-   Each variation has independent stock.
-   Variation-specific prices may be configured.
-   Sales, purchases and stock movements reference the correct
    variation.

**Done when:** A movement for one variation does not change another
variation's quantity.

### C4. Categories

-   Default categories are available.
-   Users can create and rename custom categories.
-   Products can be assigned to categories and filtered.
-   A category with linked products cannot be deleted without
    reassignment or an approved archive process.

**Done when:** Category operations preserve all linked product records.

### C5. Product archiving

-   Products with transaction history cannot be permanently deleted.
-   Such products can be archived.
-   Archived products are excluded from new sales and purchase
    selection.
-   Historical records continue to reference the product.

**Done when:** Archiving does not change historical reports or
transaction details.

### C6. Units and conversions

-   Common units for weight, volume, count, length and packaging are
    available.
-   Users may create custom units.
-   Compatible unit conversions use configured positive conversion
    factors.
-   Each product uses a consistent base unit.
-   Incompatible conversions are rejected.

**Founder decision required:** Approve precision, fractional quantity
rules and rounding behavior.

**Done when:** Equivalent quantities entered in compatible units produce
the same stored base quantity within the approved precision, and display
rounding never changes stored quantities.

### C7. Opening inventory

-   Users can enter opening stock quantities and estimated costs.
-   Opening stock is recorded as a distinct movement.
-   It is not fabricated as a sale or supplier purchase.
-   Missing opening cost must be identified as missing, not treated as
    zero.

**Done when:** Opening stock appears in quantity and valuation records
with its opening source and cost completeness status.

### C8. Stock state model

For each product or variation, Stockwise must distinguish:

-   **Physical on-hand:** Total units physically held, including
    reserved and damaged/unavailable units.
-   **Reserved:** Units allocated to confirmed orders but not yet
    completed.
-   **Damaged/unavailable:** Units physically held but not available for
    sale. The treatment of missing/lost quantities is a separate pending
    decision and must not be inferred from this label.
-   **Available to sell:** Physical on-hand minus reserved minus
    damaged/unavailable.

The proposed available-to-sell formula is recorded as BR-005 in
Section 5.1. It remains subject to founder approval. The system must
not implement a competing formula.

The system must prevent sales and reservations from using unavailable
quantities.

**Done when:** Every stock movement updates the correct quantity state
and the displayed quantities reconcile with the movement history.

### C9. Low-stock monitoring

-   User can set a minimum threshold per product or variation.
-   Low-stock status is triggered when available-to-sell quantity is
    less than or equal to the threshold.
-   Status updates after purchases, sales, reservations, production,
    returns and adjustments.

**Done when:** The same low-stock result appears consistently in
inventory, dashboard and notifications.

### C10. Search and filtering

-   Search by product name.
-   Filter by category, inventory type and low-stock status.
-   Archived products are distinguishable.
-   Results are restricted to the user's business.

**Done when:** Search and filters return only matching records from the
authenticated business.

### C11. CSV inventory import

-   User can download a supported template.
-   Upload validation identifies row number, field and error.
-   Duplicate matching follows an approved policy.
-   User reviews the import summary before confirmation.
-   Import outcome is explicit: all-or-nothing or valid-rows-only, as
    approved.
-   Retrying an import cannot duplicate records.

**Founder/product decision required:** Approve whether valid rows may be
imported when other rows fail.

**Done when:** A test file containing valid, invalid and duplicate rows
produces the documented outcome without silently creating incomplete or
duplicate products.

## Module D --- Purchases and suppliers

### D1. Supplier records

-   Supplier name is required.
-   Contact details are optional.
-   Users can edit supplier details.
-   Supplier profiles show purchases, payments and outstanding balance.

**Done when:** Supplier data is business-isolated and linked purchases
reconcile with its balance.

### D2. Purchase recording

-   A purchase may contain multiple products or variations.
-   Each line records quantity and purchase price.
-   Purchase date is recorded.
-   Supplier may be selected or left unspecified under the approved
    unassigned-purchase policy.
-   Saving a purchase increases physical stock.
-   Purchase stock movements and costing changes are linked to the
    purchase.

**Done when:** One successful purchase updates stock and purchase
history exactly once.

### D3. Purchase costing

For purchased stock, weighted average cost is:

`New average unit cost = (Existing inventory value + New eligible purchase value) / (Existing eligible quantity + New purchased quantity)`

All quantities and costs must use consistent base units.

Example: - Existing: 10 kg at ₦2,000/kg. - Purchase: 10 kg at
₦2,500/kg. - New average: ₦2,250/kg.

The calculation must define treatment of zero existing quantity, opening
stock, purchase corrections, purchase returns and additional purchase
costs.

**Founder decision required:** Confirm which purchase costs are included
in the inventory cost basis and approve rounding.

**Done when:** The founder-approved cost basis and rounding policy are
implemented, and tests cover zero existing quantity, opening stock,
eligible additional purchase costs, corrections and returns. Do not
finalise costing behavior while any required policy remains unresolved.

### D4. Purchase payments and supplier credit

-   One purchase can have multiple payment records.
-   Each payment records amount, date and method.
-   Supported methods include cash, bank transfer, POS and custom.
-   Total eligible payments cannot exceed the amount due unless an
    approved overpayment workflow exists.
-   Payment status is unpaid, partially paid or paid.
-   Outstanding supplier balance is calculated from eligible purchase
    obligations less eligible payments.

**Done when:** Purchase, payment and supplier balances reconcile after
full payment, partial payment and correction.

### D5. Unassigned purchases

**Proposed requirement requiring approval:**

A purchase without a supplier may be recorded. Any unpaid amount must be
shown as an unassigned payable and must not be included in a named
supplier's balance. A later supplier association must be traceable.

**Done when:** Reports distinguish named supplier balances from
unassigned payables.

### D6. Purchase history

-   Users can view and filter purchases by date and supplier.
-   Purchase details show lines, quantities, prices, total and payment
    history.
-   Historical values remain traceable.

**Done when:** Purchase history totals reconcile with the underlying
purchase and payment records.

## Module E --- Sales and customers

### E1. Sales recording

-   A sale can contain multiple products or variations.
-   Each line records quantity and transaction selling price.
-   User may override the current product selling price for that sale.
-   User may optionally associate a customer.
-   Stock availability is validated before completion.
-   A successfully saved direct sale is completed.
-   Stock is deducted once.
-   Historical prices remain unchanged when product defaults change.

**Done when:** A sale creates one completed transaction, correct stock
movements and the correct financial records.

### E2. Discounts

-   Fixed or percentage discounts may be applied to a line or whole
    sale.
-   Discount values are validated.
-   Discounts cannot create a negative payable amount.
-   The system records original line values, discount values and final
    payable amount.
-   The order of applying line and sale-level discounts must be
    consistent and documented.

**Founder/product decision required:** Approve how sale-level discounts
are allocated across lines for return and COGS reporting.

**Done when:** The displayed and stored payable total matches the
approved discount calculation for line and sale-level cases.

### E3. Customer records

-   Customer name is required.
-   Contact details are optional.
-   Duplicate warnings may be shown for matching contact information.
-   Customer profile displays sales, orders, payments and outstanding
    balance.

**Done when:** Customer history and balances reconcile with linked
transactions.

### E4. Customer payments

-   A sale or order may have multiple payment entries.
-   Each entry records amount, date and method.
-   Multiple methods may be used for one transaction.
-   Payment status is unpaid, partially paid or paid.
-   Eligible payments cannot exceed amount due unless an approved
    credit/refund process applies.

**Done when:** Combined payments update outstanding balance and payment
status correctly.

### E5. Payment methods

-   Cash, bank transfer and POS are predefined.
-   User may create custom methods.
-   Each payment entry retains its own method and amount.

**Done when:** A transaction paid by multiple methods displays and
exports each component correctly.

## Module F --- Customer orders

### F1. Order creation

-   Orders are separate from completed sales.
-   An order can contain multiple products or variations, quantities and
    agreed prices.
-   Pending order creation does not reserve stock.
-   Customer may be selected or created.
-   Advance payments may be recorded.

**Done when:** Saving a pending order creates no stock deduction or
reservation.

### F2. Order statuses

Supported statuses: - Pending. - Confirmed. - Processing. - Ready. -
Completed. - Cancelled.

**Founder/product decision required:** Approve the complete permitted
transition matrix, including cancellation from Processing and Ready.

Users should not be forced to select every intermediate status if a
later valid status is appropriate.

**Done when:** Invalid transitions are rejected and every valid status
change is traceable.

### F3. Stock reservation

-   Confirmation requires sufficient available-to-sell quantity.
-   Confirmed orders reserve the required quantities.
-   Reserved stock remains part of physical on-hand stock.
-   Reserved stock cannot be used for another order or direct sale.
-   Duplicate confirmation cannot reserve stock twice.

**Done when:** Available-to-sell stock decreases by the reservation
amount while physical on-hand stock remains unchanged.

### F4. Order completion

-   Whole-order fulfilment is the proposed MVP default.
-   All ordered quantities must be fulfilled before completion.
-   Completion converts reserved quantities into completed stock
    deductions.
-   A completed sale is created or linked.
-   Payment records remain linked.
-   Revenue is recognised under the approved completed-sale rule.

**Founder decision required:** Confirm that partial fulfilment is
excluded from MVP.

**Done when:** Completing an order deducts reserved stock exactly once
and creates a reconcilable sale.

### F5. Order cancellation and deposits

-   Cancellation releases outstanding reservations.
-   Original payments remain recorded.
-   Refunds are separate records.
-   The original order remains accessible.
-   Cancelled orders are not completed sales.

**Founder decision required:** Approve whether cancelled deposits may be
refunded, retained as customer credit or subject to an explicitly
recorded cancellation fee.

**Done when:** Cancellation updates stock, customer balance and
refund/credit records according to the approved policy without counting
the deposit as completed sales revenue.

## Module G --- Expenses

### G1. Expense recording

-   Description, amount and date are required.
-   Category may be predefined or custom.
-   Payment method is recorded.
-   Notes are optional.
-   Inventory purchases are recorded through purchases, not
    automatically as operating expenses.

**Done when:** A valid expense appears once in expense history and the
appropriate reports.

### G2. Expense correction

-   Permitted edits are traceable.
-   Voided or deleted expenses are not silently erased from audit
    history.
-   Reports use the approved corrected-record policy.

**Done when:** An expense correction changes current reporting
consistently while preserving the original value and correction history.

## Module H --- Production

### H1. Manual production entry

-   User selects a finished product.
-   User enters quantity produced.
-   User identifies raw materials consumed and quantities.
-   System validates available raw-material stock.
-   Material consumption and finished-product output are recorded
    together.
-   Production entry includes date and optional notes.

**Done when:** Either all material deductions and finished output
succeed together, or none of them are applied.

### H2. Production costing

-   Production cost is entered manually.
-   Recipe-based material deduction and automatic ingredient costing are
    excluded.
-   The approved production cost input method must be used consistently.
-   Unit production cost is retained for inventory valuation.

**Founder decision required:** Approve total batch cost as the input
with unit cost derived, or select another single method. Approve how
produced and purchased quantities are valued together.

**Done when:** Production cost can be traced from the production entry
to finished inventory valuation and subsequent COGS.

## Module I --- Stock adjustments, returns and refunds

### I1. Stock adjustments

-   User selects product or variation.
-   User enters adjustment quantity and reason.
-   Adjustment identifies whether physical, damaged/unavailable or
    another approved stock state changes.
-   Negative stock is rejected.
-   Adjustment creates a stock movement and activity record.

**Founder/product decision required:** Approve adjustment reason
categories and valuation treatment for damaged, missing, found and
count-correction events. The approved model must distinguish goods
physically held but damaged from quantities that are missing or lost.
Do not represent missing/lost quantities as physically held stock.

**Done when:** The before and after quantities, reason, cost effect and
originating user are traceable.

### I2. Stock movement history

Movement sources include: - Opening stock. - Purchases. - Sales. -
Reservations. - Order completion. - Reservation release. - Production
consumption. - Production output. - Stock adjustments. - Sales
returns. - Damaged/unavailable stock changes. - Reversals and
corrections.

Each movement records source, date, product/variation, quantity, unit,
state affected and related transaction.

**Done when:** A product's current stock state can be reconciled by
replaying its valid movement history.

### I3. Sales returns

-   Return must reference an eligible original sale.
-   Returned quantity cannot exceed eligible quantity sold after
    previous returns.
-   User records condition.
-   Resalable units return to available stock.
-   Damaged units are recorded as unavailable.
-   Return links to original sale and creates a traceable financial
    adjustment.

**Founder decision required:** Approve returned-product cost restoration
and discount allocation policy.

**Done when:** Return quantity, stock state and revenue adjustment
reconcile with the original sale and previous returns.

### I4. Refunds

-   Refund is recorded separately from the return.
-   Refund links to an eligible sale or return.
-   Amount, method and date are recorded.
-   Refund cannot exceed the eligible refundable balance.
-   Refund does not reduce sales revenue a second time.

**Done when:** Refund history and customer balances reconcile, and
duplicate refunds are prevented.

## Module J --- Notifications and activity history

### J1. In-app notifications

MVP notification baseline: low-stock notifications. Successful sale or
purchase notifications and outstanding customer or supplier payment
reminders require founder approval of their inclusion and trigger rules
(see OQ-024). Users can view notifications and mark them read. Email,
SMS and WhatsApp notifications are excluded.

**Done when:** Notifications are business-isolated, timestamped and
linked to the relevant record.

### J2. Business activity history

Record: - Product creation and edits. - Purchases and sales. - Payment
entries. - Stock adjustments. - Production. - Order status changes. -
Returns and refunds. - Transaction corrections, reversals and
cancellations.

**Done when:** Each activity identifies the affected record, action and
timestamp, and cannot expose another business's history.

## Module K --- Dashboard and reports

### K1. Dashboard

Display: - Total sales for selected period. - Recorded operating
expenses. - Outstanding customer balances. - Outstanding supplier
balances. - Low-stock products. - Recent sales and expenses. -
Best-selling products. - Stock overview. - Sales trends.

The dashboard uses one common layout across business categories. Empty
states must explain what data is missing and provide a useful next
action.

**Done when:** Dashboard figures reconcile with the underlying records
for the same period and business.

### K2. Sales report

-   Completed sales only.
-   Gross sales, discounts, returns and net sales shown separately.
-   Payment receipts shown separately from revenue.
-   Uncompleted orders excluded from completed sales revenue.
-   Report totals reconcile with eligible transactions.

**Done when:** Report totals reconcile with completed sales, discounts
and eligible returns for the selected period, while payment receipts
remain separately identified.

### K3. Expense report

-   Displays recorded operating expenses.
-   Supports category grouping and date filtering.
-   Excludes inventory purchases.
-   Totals reconcile with eligible expense records.

**Done when:** The report total matches eligible operating-expense
records for the selected period and excludes inventory purchases.

### K4. Profit report

Use the canonical definitions in Section 6. Display revenue
separately from payments received; customer and supplier balances are
not profit.

Profit is an operational estimate, not a statutory accounting statement.
Taxes, depreciation, owner withdrawals, financing costs and other
unsupported adjustments are excluded.

**Critical rule:** Missing or unresolved inventory cost must never be
treated as zero. The report must identify incomplete cost information
and avoid presenting an unqualified profit figure when the data is
insufficient.

**Done when:** The report reconciles with underlying sales, return, cost
and expense records, and visibly indicates incomplete cost coverage.

### K5. Inventory report

Display: - Physical on-hand. - Reserved. - Damaged/unavailable. -
Available-to-sell. - Low-stock status. - Inventory valuation and cost
completeness status.

**Done when:** Report quantities reconcile with stock movements and the
approved valuation policy.

### K6. Customer report

-   Customer purchases.
-   Payments.
-   Outstanding balances.
-   Date and customer filters.

**Done when:** Customer totals reconcile with linked transactions and
payments.

### K7. Supplier report

-   Purchases.
-   Payments.
-   Outstanding balances.
-   Date and supplier filters.
-   Unassigned payables shown separately.

**Done when:** Supplier totals reconcile with purchase and payment
records.

### K8. Reporting periods

Available filters: - Today. - Yesterday. - Last 7 days. - Last 30
days. - This month. - Last month. - Custom date range.

Business time zone defaults to Africa/Lagos. Start date cannot be later
than end date. All reports must use consistent date boundaries.

**Done when:** The same selected date range produces consistent period
boundaries across dashboard and reports.

## Module L --- Import, export and subscriptions

### L1. CSV export

CSV export is conditional on the closed-pilot scope decision in OQ-023.
The following requirements apply only if the founder approves CSV export
for the pilot.

-   Users can export eligible records.
-   Filters are respected.
-   Columns have clear headings.
-   Exports contain only the user's business data.
-   Plan entitlements are enforced once approved.

**Done when:** Exported totals and rows match the filtered source
records.

### L2. PDF export

PDF export is deferred from the initial closed pilot unless separately
approved. When enabled, it must include report name, reporting period
and NGN formatting and reconcile with the displayed report.

**Done when:** PDF export is unavailable during the closed pilot unless
separately approved; after approval, generated files contain the required
report details and reconcile with the displayed report.

### L3. Free plan

-   Free plan does not expire.
-   Core inventory, sales, expense and basic reporting functionality
    remain available.
-   Limits must not silently remove existing records.
-   Users receive clear notice when approaching or reaching a limit.

**Founder decision required:** Approve numerical product and export
limits.

**Done when:** The approved free-plan limits are enforced, core access
remains available as specified, existing records are not removed or
hidden by a limit, and users receive the required limit notices.

### L4. Premium plan and billing

-   Freemium model is retained.
-   Premium may offer advanced analytics, higher limits and additional
    exports.
-   Monthly and annual billing are planned.
-   Provider, pricing, entitlements, renewal, cancellation,
    failed-payment and expiry rules require approval.
-   Subscription expiry must not delete or hide existing business
    records.

**Pilot decision:** Paid billing may be deferred until after
closed-pilot validation.

**Done when:** The approved provider's payment confirmation is verified
server-side, duplicate notifications do not duplicate entitlements, and
failed payments do not grant paid access.

------------------------------------------------------------------------

# 5. Business Rules

**Rule ownership:** This section is the consolidated register of
cross-module business rules. Functional requirements explain the
relevant workflows and acceptance criteria; they do not override an
approved rule here. Any rule explicitly marked proposed or requiring
founder approval remains pending and must not be treated as approved.

## 5.1 Inventory rules

**BR-001:** Each product belongs to raw materials, finished products or
packaging and supplies.

**BR-002:** Each product has an identifiable base measurement unit.

**BR-003:** Variations track stock independently.

**BR-004:** Physical on-hand, reserved, damaged/unavailable and
available-to-sell quantities are distinct.

**BR-005:** Proposed available quantity formula: physical on-hand −
reserved − damaged/unavailable. Founder approval required.

**BR-006:** Normal operations cannot create negative physical, reserved
or available quantities.

**BR-007:** Low stock occurs when available-to-sell quantity is less
than or equal to the configured minimum.

**BR-008:** Opening stock is a distinct movement.

**BR-009:** Every stock movement identifies source, date, quantity, unit
and reason or transaction.

## 5.2 Purchase rules

**BR-010:** A purchase may contain multiple product lines.

**BR-011:** A saved purchase increases physical stock once.

**BR-012:** Purchased inventory uses weighted average cost in consistent
base units.

**BR-013:** Unpaid purchase amounts become supplier obligations or
unassigned payables under the approved policy.

**BR-014:** Payment records cannot exceed eligible balances unless an
approved overpayment workflow exists.

## 5.3 Sales and payment rules

**BR-015:** A direct sale becomes completed when successfully saved.

**BR-016:** Completed sales reduce physical and available stock once.

**BR-017:** Historical sale prices remain unchanged when product
defaults change.

**BR-018:** Discounts are recorded separately from gross selling values.

**BR-019:** Outstanding customer balance = amount due − eligible
payments, adjusted by approved returns, credits and refunds.

**BR-020:** Payment status is unpaid, partially paid or paid.

**BR-021:** Payments received are not interchangeable with sales
revenue.

## 5.4 Order rules

**BR-022:** An order is not a completed sale.

**BR-023:** Pending orders do not reserve stock.

**BR-024:** Confirmed orders reserve available stock.

**BR-025:** Reserved stock cannot be allocated to another order or
direct sale.

**BR-026:** Order completion converts reserved stock into completed
deductions and creates or links a sale.

**BR-027:** Cancellation releases outstanding reservations.

**BR-028:** Advance payments are not completed sales revenue before
fulfilment.

**BR-029:** Insufficient available stock prevents order confirmation.

**BR-030:** Cancellation deposit treatment requires founder approval.

## 5.5 Production rules

**BR-031:** Production increases finished-product stock and decreases
manually specified raw-material quantities.

**BR-032:** Raw-material consumption is entered manually.

**BR-033:** Production cost is entered manually using the approved input
method.

**BR-034:** Produced finished goods must have a recorded cost before
they can contribute to a complete COGS calculation.

**BR-035:** Recipe-based automatic consumption is excluded.

## 5.6 Expense rules

**BR-036:** Operating expenses are separate from inventory purchases.

**BR-037:** Net operating profit = gross profit − recorded operating
expenses.

## 5.7 Returns and history rules

**BR-038:** A return references an eligible original sale.

**BR-039:** Returned quantity cannot exceed remaining eligible sold
quantity.

**BR-040:** Resalable and damaged returns have different stock effects.

**BR-041:** Refunds are separate payment-outflow records and must not
reduce revenue twice.

**BR-042:** Completed transaction corrections must be traceable.

**BR-043:** Completed transactions must not be silently deleted;
reversals must record corresponding stock and financial effects.

**BR-044:** Products with transaction history are archived rather than
permanently deleted.

------------------------------------------------------------------------

# 6. Financial Definitions and Reporting Rules

**Definition ownership:** The terms and calculations in this section
are the canonical financial definitions for Stockwise. Module K
describes how reports present them; it must not introduce competing
definitions. Pending costing, return, discount or valuation decisions
remain subject to the relevant Founder Decision and Release Gate.

  -----------------------------------------------------------------------
  Term                                Definition
  ----------------------------------- -----------------------------------
  Gross sales                         Total value of products sold before
                                      discounts and eligible returns

  Discounts                           Reductions applied to line or sale
                                      values

  Net sales revenue                   Gross sales less discounts and
                                      eligible sales returns

  Payments received                   Money collected from customers

  Customer outstanding balance        Amount due less eligible payments,
                                      credits and adjustments

  COGS                                Recorded inventory cost associated
                                      with completed sales

  Gross profit                        Net sales revenue less COGS

  Operating expenses                  Recorded business operating
                                      expenses excluding inventory
                                      purchases

  Net operating profit                Gross profit less recorded
                                      operating expenses

  Supplier outstanding balance        Amount owed to a named supplier for
                                      recorded purchases

  Unassigned payable                  Outstanding purchase amount not
                                      associated with a named supplier
  -----------------------------------------------------------------------

## 6.1 Reporting safeguards

1.  Revenue and cash received must be displayed separately.
2.  Inventory purchases must not be counted as operating expenses.
3.  A return and its refund must not reduce revenue twice.
4.  Missing cost must not be silently treated as zero.
5.  Stock adjustments must have approved valuation treatment.
6.  Reports must reconcile with the underlying transaction records.
7.  Reports must identify incomplete or unavailable data.
8.  Stockwise must not describe operational profit estimates as complete
    statutory accounts.

------------------------------------------------------------------------

# 7. Screen Inventory and Interface States

## 7.1 Main navigation

-   Dashboard.
-   Inventory.
-   Products.
-   Purchases.
-   Sales.
-   Orders.
-   Customers.
-   Suppliers.
-   Expenses.
-   Production.
-   Reports.
-   Notifications.
-   Settings.

The final navigation may group Products under Inventory, but all
approved capabilities must remain discoverable.

## 7.2 Required screens

### Authentication

-   Sign up.
-   Login.
-   Forgot password.
-   Reset password.
-   Authentication error.

### Onboarding

-   Business setup.
-   Onboarding checklist.
-   Demo business.

### Inventory

-   Inventory list.
-   Add/edit product.
-   Product details.
-   Categories.
-   Units and conversions.
-   Stock movement history.
-   CSV import and validation results.
-   Stock adjustment.

### Purchasing

-   Purchase list.
-   New purchase.
-   Purchase details.
-   Supplier list.
-   Add/edit supplier.
-   Supplier details.
-   Supplier payment.

### Sales and customers

-   Sales list.
-   New sale.
-   Sale details.
-   Customer list.
-   Customer details.
-   Customer payment.

### Orders

-   Order list.
-   New order.
-   Order details.
-   Order payment.

### Expenses and production

-   Expense list.
-   Add/edit expense.
-   Expense details.
-   Production list.
-   New production.
-   Production details.

### Returns and reports

-   Returns list.
-   Record return.
-   Refund recording.
-   Reports overview.
-   Sales, expense, profit, inventory, customer and supplier reports.

### Settings

-   Business settings.
-   Account settings.
-   Subscription.
-   Notifications.
-   Data export.
-   Delete account.

## 7.3 Required interface states

  -----------------------------------------------------------------------
  State                               Required behavior
  ----------------------------------- -----------------------------------
  Loading                             Show a clear loading indicator
                                      while data is retrieved.

  Empty                               Explain that no records exist and
                                      offer a relevant next action.

  Error                               Explain what failed and provide a
                                      recovery action where possible.

  Validation                          Identify the field or transaction
                                      that needs correction.

  Success                             Confirm completion only after the
                                      server confirms the operation.

  Permission denied                   Prevent access and explain that the
                                      action is not permitted.

  Network failure                     Explain that the operation could
                                      not be confirmed; do not show false
                                      success.

  Pending operation                   Show that the operation is still
                                      being processed and prevent
                                      duplicate submission.

  Session expired                     Require authentication again
                                      without exposing protected data.

  Incomplete financial data           Explain which costs or records are
                                      missing and how that affects the
                                      displayed figure.
  -----------------------------------------------------------------------

## 7.4 Mobile usability requirements

-   Navigation adapts to narrow screens.
-   Forms fit mobile viewports.
-   Primary actions remain reachable.
-   Product search and selection remain practical with large catalogues.
-   Sales supports multiple items and payment methods.
-   Tables use responsive layouts or deliberate horizontal scrolling.
-   Important transaction status and confirmation remain visible.
-   The application works in supported mobile browsers without
    installation.

------------------------------------------------------------------------

# 8. Non-Functional Requirements

## 8.1 Performance

The following targets are proposed and require approval of test
conditions before final acceptance.

-   Core pages usable within 3 seconds under agreed normal test
    conditions.
-   Initial application load within 5 seconds under those conditions.
-   Common save actions respond within 2 seconds under normal
    conditions.
-   Pilot-sized reports return within 5 seconds.
-   Large lists use pagination or another bounded retrieval approach.
-   Dashboard requests retrieve only required data.
-   Exports provide progress or completion feedback.

**Acceptance condition:** Define supported browsers, representative
devices, network profile, dataset size and measurement method before
treating these values as binding.

## 8.2 Transaction integrity

-   Inventory and related financial changes must be processed
    consistently.
-   A failed transaction must not leave stock updated without its
    corresponding transaction.
-   Related payments, stock movements and source records must reconcile.
-   Repeated submissions must not duplicate transaction effects.
-   Corrections and reversals must preserve history.

## 8.3 Network reliability

-   Stockwise is online-only for MVP.
-   Failed operations must not be presented as successful.
-   The application must distinguish failed, pending and successful
    operations.
-   Retry must not duplicate an operation.
-   Preserve unsaved form data for explicitly supported forms and tested
    failure cases.

## 8.4 Security

-   Protected routes require authentication.
-   Passwords are never stored in plain text.
-   Business ownership checks are enforced server-side.
-   Users can access only their own business records.
-   Sessions are protected and invalidated on logout.
-   Password recovery is time-limited and protected.
-   Payment provider secrets are never exposed in frontend code.
-   Sensitive information is excluded from inappropriate logs and public
    responses.
-   Cross-business access attempts are rejected.

## 8.5 Privacy

Stockwise may collect account, business, product, customer, supplier,
sales, purchase, expense, payment-entry, subscription and operational
activity information.

-   Only the authenticated owner can access business records in MVP.
-   Customer and supplier data remain within the associated business.
-   Operational access to production data must be authorised.
-   Deletion and retention follow the approved policy.
-   Exports contain only the owner's eligible business records.

## 8.6 Backup and recovery

**Before the closed pilot:**

-   A documented minimum database backup and restoration procedure must
    exist.
-   A restoration test must be completed and its result recorded.
-   Access to backups must be restricted.

**Before public launch:**

-   Backup completion must be monitored.
-   Recovery expectations and retention periods must be documented.
-   The operational backup and restoration process must be validated.

**Founder decision required:** Approve backup frequency, retention
period, recovery time objective and recovery point objective before
public launch. The implementation approach remains subject to the
approval boundaries in `AGENTS.md`.

## 8.7 Financial precision

-   Monetary calculations must use appropriate decimal precision.
-   Floating-point approximation must not create inconsistent totals.
-   Stored and displayed totals must reconcile.
-   Rounding rules must be documented.
-   Quantity precision and currency precision must be handled
    separately.

## 8.8 Accessibility

-   Primary controls support keyboard navigation.
-   Focus is visible.
-   Forms have identifiable labels.
-   Status is not communicated by colour alone.
-   Contrast should meet WCAG 2.2 AA expectations where applicable.
-   Tables use appropriate headings.
-   Important status changes are communicated accessibly.

## 8.9 Responsiveness

-   Desktop supports full navigation and data tables.
-   Tablet layouts adapt to available width.
-   Mobile navigation collapses appropriately.
-   Forms and primary actions remain usable on small screens.
-   Data tables use responsive alternatives or deliberate horizontal
    scrolling.

## 8.10 Time handling

-   Business time zone defaults to Africa/Lagos.
-   Transaction dates are stored consistently.
-   Reports use consistent local date boundaries.
-   Date filters are applied consistently across dashboard and reports.

## 8.11 Cost discipline

-   Avoid unnecessary infrastructure for a 20--50-business pilot.
-   Prefer managed services where they reduce operational burden.
-   Monitor hosting, database, storage and third-party costs.
-   External services must have a clear product purpose.
-   AI costs are not applicable to MVP.

------------------------------------------------------------------------

# 9. Implementation Boundary

The confirmed technology stack, package manager, styling approach and
development environment are maintained in `AGENTS.md`. That document
governs coding-agent behaviour and implementation practices; it does
not redefine product requirements.

This PRD defines product outcomes and does not prescribe database
schemas, SQL, source code or infrastructure implementation.

------------------------------------------------------------------------

# 10. Risks and Mitigations

  -----------------------------------------------------------------------
  Risk                    Impact                  Mitigation
  ----------------------- ----------------------- -----------------------
  MVP complexity          Delayed delivery and    Prioritise core pilot
                          poor testing            workflows and defer
                                                  secondary capabilities

  Incorrect costing       Misleading profit and   Approve costing rules
                          stock value             and test known examples

  Stock inconsistency     Overselling and         Atomic updates,
                          inaccurate stock        duplicate protection
                                                  and movement history

  Poor adoption           Low activation and      Mobile usability,
                          retention               onboarding, import and
                                                  pilot observation

  Business-specific needs Some segments may not   Validate multiple
                          fit                     categories and retain
                                                  common configurable
                                                  model

  Data access             Business data exposure  Server-side ownership
  vulnerability                                   checks and
                                                  cross-business security
                                                  tests

  Payment provider        Incorrect subscription  Verify provider
  failure                 access                  confirmations and make
                                                  paid billing a later
                                                  dependency

  Network interruptions   Lost or duplicated      Operation references,
                          transactions            status checks and safe
                                                  retry

  Inadequate backup       Business record loss    Documented and tested
                                                  backup restoration

  Incomplete opening      Incorrect valuation     Identify missing cost
  stock                                           and provide review
                                                  before reports rely on
                                                  it

  Financial terminology   Misinterpretation of    Plain-language
  confusion               results                 definitions and visible
                                                  report explanations
  -----------------------------------------------------------------------

## 10.1 Assumptions requiring validation

-   Small businesses need a centralised management application.
-   Owner-only access is sufficient for the initial pilot.
-   A common inventory model can serve the selected business categories.
-   Manual production entries are sufficient initially.
-   Weighted average costing is acceptable to target users.
-   CSV import is sufficient for initial migration.
-   Users understand revenue versus money received when explained
    clearly.
-   A shared dashboard can serve different business categories.
-   Core functionality can remain free while advanced functionality is
    monetised.
-   Online-only access is acceptable for the initial pilot.
-   Users can provide sufficiently reliable opening inventory
    information.
-   Manual production costing provides useful initial cost visibility.

Validate through interviews, usability testing, pilot usage and observed
transaction workflows.

------------------------------------------------------------------------

# 11. Edge Cases and Expected Behavior

**Test-case ownership:** This table is a consolidated index of
cross-cutting scenarios for design and verification. The applicable
functional requirement and approved business rule define the expected
product behavior. An edge-case row does not approve a pending proposal
or override an unresolved Founder Decision; pause and obtain approval
where the expected behavior depends on one.

  --------------------------------------------------------------------------
  ID                      Situation               Required behavior
  ----------------------- ----------------------- --------------------------
  EC-001                  Duplicate product       Warn and apply approved
                                                  matching policy; do not
                                                  silently duplicate exact
                                                  matches

  EC-002                  Zero available stock    Display zero/out of stock
                                                  and block normal
                                                  sale/reservation

  EC-003                  Negative stock attempt  Reject operation; make no
                                                  partial changes

  EC-004                  Invalid quantity        Reject invalid values and
                                                  identify the field

  EC-005                  Different compatible    Convert using configured
                          units                   factor

  EC-006                  Missing conversion      Reject without changing
                                                  stock

  EC-007                  Product variation       Update only selected
                                                  variation

  EC-008                  Delete product with     Prevent permanent
                          history                 deletion; offer archive

  EC-009                  Low-stock threshold     Update status and generate
                          reached                 in-app notification

  EC-010                  Duplicate purchase      Save stock and purchase
                          submission              effects once

  EC-011                  Unpaid purchase         Record outstanding
                                                  supplier obligation or
                                                  unassigned payable

  EC-012                  Excessive supplier      Reject unless approved
                          payment                 overpayment workflow
                                                  exists

  EC-013                  Purchase price changes  Recalculate eligible
                                                  weighted average; preserve
                                                  historical purchase price

  EC-014                  Sale exceeds available  Reject without partial
                          stock                   sale or stock deduction

  EC-015                  Partially paid sale     Save sale, payment and
                                                  outstanding balance

  EC-016                  Multiple payment        Retain each payment amount
                          methods                 and method

  EC-017                  Insufficient order      Keep order pending; do not
                          stock                   reserve

  EC-018                  Duplicate reservation   Reserve once

  EC-019                  Order cancellation      Release outstanding
                                                  reservation and retain
                                                  payment history

  EC-020                  Advance payment         Track separately from
                                                  completed revenue before
                                                  fulfilment

  EC-021                  Historical sale         Use authorised traceable
                          correction              correction or reversal

  EC-022                  Return exceeds eligible Reject without stock or
                          quantity                financial change

  EC-023                  Damaged return          Record as unavailable; do
                                                  not add to sellable stock

  EC-024                  Duplicate refund        Prevent duplicate refund
                                                  and excess refundable
                                                  amount

  EC-025                  Insufficient raw        Reject production without
                          materials               partial consumption

  EC-026                  Missing production cost Follow approved policy; do
                                                  not silently assume zero

  EC-027                  Production cost         Preserve original and
                          correction              correction history;
                                                  recalculate under approved
                                                  policy

  EC-028                  Negative expense        Reject

  EC-029                  Inventory purchase      Keep inventory purchase in
                          entered as expense      purchasing workflow

  EC-030                  Report with no          Show zero or empty state;
                          transactions            do not include unrelated
                                                  records

  EC-031                  Monetary rounding       Apply documented precision
                                                  and reconcile
                                                  displayed/exported totals

  EC-032                  Expired session         Deny protected access and
                                                  require login

  EC-033                  Cross-business access   Reject and do not return
                          attempt                 protected information

  EC-034                  Network interruption    Show pending/failed
                                                  status; check operation
                                                  before retry; prevent
                                                  duplicates

  EC-035                  Account deletion        Follow approved
                                                  confirmation, retention
                                                  and deletion policy

  EC-036                  Damaged stock           Exclude from
                                                  available-to-sell; retain
                                                  physical and damaged
                                                  quantities separately

  EC-037                  Missing product cost    Mark affected sale/report
                                                  incomplete; do not treat
                                                  cost as zero

  EC-038                  Cancelled order with    Apply approved
                          deposit                 refund/credit/obligation
                                                  policy; do not recognise
                                                  completed revenue

  EC-039                  Purchase without        Show unpaid amount as
                          supplier                unassigned payable under
                                                  approved policy

  EC-040                  CSV contains mixed      Show row-level validation
                          valid and invalid rows  and apply approved
                                                  all-or-nothing or
                                                  valid-row import policy

  EC-041                  Repeated operation      Check operation status and
                          after timeout           prevent duplicate
                                                  transaction effects

  EC-042                  Product cost changes    Preserve historical
                                                  transaction cost; apply
                                                  new cost only according to
                                                  approved costing policy

  EC-043                  Partial return with     Allocate original discount
                          discount                using approved line
                                                  allocation policy

  EC-044                  Concurrent sale and     Ensure only one operation
                          reservation             can consume the same
                                                  available quantity

  EC-045                  Archived product in     Retain historical
                          report                  reporting and distinguish
                                                  archived status

  EC-046                  Interrupted export      Do not present incomplete
                                                  export as successful;
                                                  allow safe retry
  --------------------------------------------------------------------------

------------------------------------------------------------------------

# 12. Open Questions and Founder Decisions

The following are not confirmed decisions. They must be approved before
the affected functionality is finalised.

  ----------------------------------------------------------------------------------------
  ID             Decision             Why it matters   Recommended option Blocks
  -------------- -------------------- ---------------- ------------------ ----------------
  OQ-001         Free-plan product    Subscription     Keep core          Paid-plan launch
                 and export limits    enforcement      operations free;   
                                                       set limits after   
                                                       pilot evidence     

  OQ-002         Monthly and annual   Billing          Validate           Paid-plan launch
                 premium prices                        willingness to pay 
                                                       before setting     
                                                       prices             

  OQ-003         Subscription payment Billing          Evaluate provider  Paid-plan launch
                 provider             implementation   fees, reliability  
                                                       and recurring      
                                                       billing            

  OQ-004         Account deletion     Privacy and      Clear confirmation Public launch
                 grace period and     legal handling   and legally        
                 retention                             compliant          
                                                       retention          

  OQ-005         Email verification   Account security Verified email     Authentication
                 and session expiry                    before business    release
                                                       operations; secure 
                                                       idle and absolute  
                                                       expiry             

  OQ-006         Production cost      Costing          Total batch cost   Production
                 input                                 with derived unit  costing
                                                       cost               

  OQ-007         Mixed                Valuation and    One documented     Production and
                 purchased/produced   COGS             weighted-average   profit
                 stock costing                         policy across      
                                                       eligible inbound   
                                                       stock              

  OQ-008         Returned product     Inventory value  Restore original   Returns and
                 cost restoration     and COGS         recorded cost for  profit
                                                       resalable returned 
                                                       units; damaged     
                                                       units remain       
                                                       unavailable        

  OQ-009         Unit conversion      Quantity         Internal precision Unit conversions
                 precision            accuracy         retained; display  
                                                       rounding only      

  OQ-010         Cancelled order      Customer         Preserve payment;  Orders and
                 deposits             balances and     explicit refund or payments
                                      revenue          customer-credit    
                                                       outcome            

  OQ-011         Partial order        Order lifecycle  Exclude from MVP;  Order release
                 fulfilment                            whole-order        
                                                       completion         

  OQ-012         Final pilot success  Launch decision  Review proposed    Pilot evaluation
                 thresholds                            targets after      
                                                       defining           
                                                       measurement        

  OQ-013         Hosting and          Operational      Establish a pilot  Operational
                 third-party cost     sustainability   spending threshold scaling
                 budget                                                   

  OQ-014         Binding performance  Release          Define test        Final acceptance
                 test targets         acceptance       device, browser,   
                                                       network and        
                                                       dataset            

  OQ-015         Damaged and          Profit and stock Separate quantity  Inventory
                 unavailable stock    value            state and approve  valuation
                 valuation                             cost/write-off     
                                                       treatment          

  OQ-016         Stock adjustment     Profit and stock Define lost,       Adjustments
                 categories and       value            damaged, found and 
                 valuation                             count-correction   
                                                       behavior           

  OQ-017         Discount allocation  Partial return   Allocate original  Returns
                 on returns           accuracy         sale discount      
                                                       proportionally to  
                                                       returned lines     

  OQ-018         Purchase ancillary   Inventory cost   Decide whether     Costing
                 costs                basis            transport and      
                                                       other direct       
                                                       purchase costs     
                                                       enter inventory    
                                                       cost               

  OQ-019         Unassigned unpaid    Supplier         Track separately   Purchase release
                 purchases            balances         from named         
                                                       supplier balances  

  OQ-020         CSV partial import   Data migration   Decide             CSV import
                 policy                                all-or-nothing     
                                                       versus valid rows  
                                                       only               

  OQ-021         Backup frequency and Data loss risk   Define backup      Public launch
                 recovery targets                      schedule,          
                                                       retention,         
                                                       recovery time and  
                                                       recovery point     

  OQ-022         Order transition     Order behavior   Permit only        Orders
                 matrix                                documented         
                                                       transitions; allow 
                                                       skipping           
                                                       irrelevant         
                                                       intermediate       
                                                       statuses           
  ----------------------------------------------------------------------------------------

**OQ-023 — CSV export inclusion in the closed pilot**

Confirm whether CSV export is part of the initial closed pilot or is
deferred. Until approved, do not treat CSV export as a closed-pilot
commitment. If approved, confirm eligible records, fields and any plan
restrictions.

**Blocks:** CSV export implementation.

**OQ-024 — Non-low-stock notification scope and triggers**

Confirm whether successful sale/purchase notifications and customer or
supplier payment reminders are included in the pilot. If included,
approve the event triggers, timing, frequency and conditions for each
notification type. Low-stock notifications remain the MVP baseline.

**Blocks:** Implementation of successful transaction and payment
reminder notifications.

**OQ-025 — Account deletion workflow in the closed pilot**

Confirm whether users must be able to initiate account deletion during
the closed pilot or whether the complete deletion workflow may be
introduced before public launch. The deletion and retention policy in
OQ-004 remains mandatory before public launch.

**Blocks:** Account deletion workflow implementation.

------------------------------------------------------------------------

# 13. Release Gates

## Gate A --- Before implementing core inventory, purchasing and sales

-   Confirm stock state model, including the distinction between
    physically held damaged stock and missing/lost quantities.
-   Confirm unit precision.
-   Define duplicate transaction prevention.
-   Define correction and reversal principles.
-   Confirm financial precision.
-   Approve purchase inventory-cost basis, including eligible ancillary
    costs and rounding.
-   Approve the treatment of purchases without a named supplier and
    unassigned payables.

## Gate B --- Before implementing production and profit

-   Confirm production cost input.
-   Confirm mixed purchased/produced stock valuation.
-   Confirm stock adjustment valuation.
-   Confirm missing-cost behavior.
-   Confirm return-cost restoration and discount allocation.

## Gate C --- Before implementing orders and payments

-   Confirm order transition matrix.
-   Confirm whole-order or partial fulfilment.
-   Confirm cancelled deposit treatment.
-   Confirm refund and customer-credit rules.

## Gate D --- Before pilot

-   Approve account verification and session rules.
-   Define mobile and network acceptance tests.
-   Define pilot metrics and measurement procedures.
-   Test business data isolation.
-   Complete and record a restoration test using the documented minimum
    backup procedure.
-   Test all core transaction reconciliation cases.

## Gate E --- Before public and paid launch

-   Approve deletion and retention policy.
-   Select subscription payment provider.
-   Approve premium pricing and entitlements.
-   Test payment confirmation, renewal, cancellation and expiry.
-   Approve binding performance targets.
-   Approve backup frequency, retention, recovery time objective and
    recovery point objective.
-   Complete operational backup and recovery validation.

## Gate F --- Before implementing CSV import or export

-   Approve the CSV import duplicate-matching and partial-import policy.
-   Confirm whether CSV export is included in the closed pilot or deferred.
-   Approve the records and fields eligible for export and any applicable
    plan restrictions.
-   Verify that import retries and exports cannot create duplicate,
    incomplete or cross-business data effects.

## Gate G --- Before implementing optional notification types

-   Approve whether successful sale/purchase notifications and payment
    reminders are included in the pilot.
-   Approve the triggers, timing, frequency and eligibility rules for
    each included notification type.

## Gate H --- Before implementing account deletion

-   Confirm whether account deletion is required in the closed pilot or
    may be deferred until before public launch.
-   Do not implement deletion or retention behavior until the approved
    policy and required safeguards are documented.

------------------------------------------------------------------------

# 14. PRD v0.2 Reliability Checklist

  -----------------------------------------------------------------------
  Check                               Status
  ----------------------------------- -----------------------------------
  Major features have a clear purpose Addressed

  Major user actions have defined     Addressed; verify in design and
  system responses                    test cases

  Important calculations have         Addressed
  formulas or explicit open decisions 

  Major features have Done When       Addressed
  criteria                            

  Important errors and edge cases are Addressed
  documented                          

  Financial metrics use consistent    Addressed; unresolved policies
  definitions                         remain marked

  Stock movements are traceable       Addressed

  Historical corrections cannot       Addressed
  silently rewrite records            

  Unapproved decisions are clearly    Addressed
  labelled                            

  MVP remains focused on              Addressed through pilot deferrals
  small-business operations           

  Product designer can derive core    Intended; validate with prototype
  workflows                           testing

  Developer can identify unresolved   Addressed
  implementation gates                

  Tester can derive core acceptance   Intended; derive test cases before
  scenarios                           release
  -----------------------------------------------------------------------

**Important:** This is an improved requirements draft, not evidence that
the unresolved founder decisions have been approved. The P0 release
gates remain mandatory.

------------------------------------------------------------------------

# 15. Document Control

  Field              Value
  ------------------ ---------------------------------------------------
  Document           Stockwise Product Requirements Document
  Version            0.2
  Product version    MVP v1.0
  Status             Revised audit draft --- pending founder decisions
  Previous version   PRD v1.0, 26 November 2026
  Revision date      27 November 2026
  Product owner      To be confirmed
  Primary market     Nigeria
  Primary currency   NGN

**Change authority:** Changes to approved scope, financial rules, stock
behavior or acceptance criteria must be reviewed and documented.
Developers and AI coding agents must not silently resolve product
decisions. The technical stack and agent operating instructions are
maintained separately in `AGENTS.md`.

**End of PRD v0.2.**
