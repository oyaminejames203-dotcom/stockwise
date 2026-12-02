# Stockwise PRD v0.1 — Discovery Questions and Answers

**Product:** Stockwise  
**Document:** Original product discovery interview  
**Coverage:** Questions 1–63  
**Purpose:** Preserve the discovery questions, recommendations, options and answers provided by the founder.

> **Note:** The questions and answers below are organised from the material provided. Where an answer was not included in the supplied text, it is marked **Not provided** rather than inferred.

---

## Question 1: Which types of inventory should Stockwise support?

My initial recommendation is to support these three types:

### A. Raw materials

Ingredients and materials used to make other products.

Examples: Flour, sugar, butter, fabric and beads.

### B. Finished products

Products ready to be sold to customers.

Examples: Cakes, dresses, shoes and skincare products.

### C. Packaging and supplies

Materials used to package, store or deliver products.

Examples: Cake boxes, nylon bags, containers and shopping bags.

Would you want Stockwise to support all three inventory types, or should we simplify the initial version?

**My answer:** Support all three types.

---

## Question 2: How should stock movement work?

Consider this example:

Relish Oasis has:
- 10 kg of flour.
- 5 kg of sugar.
- 20 cake boxes.
- 5 finished cakes.

A customer buys 2 cakes.

There are two possible approaches:

### Option A — Manual stock management

The business owner records the sale of 2 cakes and manually updates the quantities of ingredients and packaging used.

### Option B — Automatic stock deduction through recipes

The business owner defines a recipe for each product. For example, one cake uses 1 kg of flour, 500 g of sugar and one cake box.

When 2 cakes are sold, Stockwise automatically deducts the corresponding quantities from inventory.

My recommendation: Start with Option A if we want a lean MVP. Option B introduces recipe management, ingredient conversions, production workflows and additional validation requirements.

However, it could be a valuable differentiator for manufacturing and food businesses later.

Which approach would you prefer?

**My answer:** I would like B, since it would be easier due to time management, but let's start with Option A.

---

## Question 3: Should businesses have different inventory configurations?

For example, should a fashion vendor be able to record sizes and colours, while a cosmetics seller can record expiry dates?

My recommendation is to have a common inventory system with optional product attributes rather than building separate inventory systems for each business category.

Would you prefer that approach?

**My answer:** Yes.

---

## Question 4: How should products be identified and organised?

I recommend allowing users to organise inventory using:
- Product name.
- Product category.
- Inventory type (raw material, finished product or packaging).
- Unit of measurement.
- Cost price.
- Selling price (where applicable).
- Current quantity.
- Minimum stock level.

For businesses that need variations, users could also create product variations.

Examples:
- Fashion: T-shirt — Small, Medium, Large.
- Cosmetics: Body cream — 100ml, 250ml, 500ml.
- Bakery: Brownies — Box of 6, Box of 12.

Would you want Stockwise to support product variations in the MVP?

**My answer:** Yes.

---

## Question 5: Which units of measurement should Stockwise support?

This matters because businesses don't all measure stock the same way.

| Category | Units |
|---|---|
| Weight | kg, g |
| Volume | L, ml |
| Quantity | Pieces, units, packs |
| Length | Metres, centimetres |
| Packaging | Boxes, cartons, bags |

My recommendation is to let users select a unit when creating a product, rather than forcing every business to use the same unit.

Should users also be able to create custom units?

**My answer:** Yes.

---

## Question 6: How should Stockwise handle low stock?

For example, a cosmetics seller has 20 bottles of body lotion and wants to be notified when stock reaches 5.

I recommend:
- Users can set a minimum stock level for each product.
- Stockwise flags products when available stock reaches or falls below that level.
- Users can view all low-stock products in one place.

Should we include this in the MVP?

**My answer:** Yes.

---

## Question 7: How should stock purchases and restocking work?

Imagine Relish Oasis purchases:
- 25 kg of flour.
- 10 kg of sugar.
- 50 cake boxes.

When recording this purchase, what information should Stockwise capture?

My recommendation:

| Information | Example |
|---|---|
| Product | Flour |
| Quantity purchased | 25 kg |
| Purchase cost | ₦45,000 |
| Supplier | ABC Foods |
| Purchase date | 26 November 2026 |
| Additional notes | Monthly ingredient restock |

I also recommend that recording a purchase automatically increases available inventory.

**Should Stockwise also support partial purchases and multiple products in one purchase transaction?**

For example, recording flour, sugar and butter together under one supplier purchase.

**My answer:** Yes.

---

## Question 8: How should sales be recorded?

There are two possible approaches:

### Option A — Quick sale

The business owner selects a product, enters the quantity and selling price, and saves the sale.

### Option B — Detailed sales transaction

The business owner creates a transaction containing:
- One or multiple products.
- Individual quantities and selling prices.
- Discounts, where applicable.
- Customer information (optional).
- Payment method.
- Payment status.
- Sale date.

My recommendation is Option B, but keep the form simple and allow customers to remain anonymous.

This gives us a foundation for proper sales reports without requiring a separate invoicing system.

Which approach would you prefer?

**My answer:** Option B.

---

## Question 9: How should Stockwise handle payments?

A customer might pay:
- Fully in cash.
- Fully by bank transfer.
- Fully through POS.
- Partially, with the balance paid later.

Should Stockwise support all these payment situations in the MVP?

My recommendation is to support:
- Cash.
- Bank transfer.
- POS.
- Other/custom payment methods.
- Paid, partially paid and unpaid statuses.

One important distinction: recording a sale and recording payment are different activities. A sale can exist even when the customer hasn't paid in full.

Would you want this level of payment tracking in the MVP?

**My answer:** Yes.

---

## Question 10: How should business expenses work?

Consider a bakery recording expenses such as:
- Electricity.
- Transportation.
- Staff payments.
- Packaging.
- Equipment repairs.
- Internet subscriptions.
- Rent.

I recommend an expense module with:
- Expense name or description.
- Expense category.
- Amount.
- Date.
- Payment method.
- Optional notes.

Users should also be able to create custom expense categories.

Should Stockwise support recurring expenses, such as monthly rent or subscriptions, in the MVP?

My recommendation is to start with manual expense recording and leave automatic recurring expense generation for later.

**My answer:** Start with manual expense recording.

---

## Question 11: How should customers be managed?

There are two approaches:

### Option A — Basic customer records

Users can optionally attach a customer to a sale using their name and phone number. Stockwise maintains a customer list and their purchase history.

### Option B — Customer management

Everything in Option A, plus:
- Outstanding balances.
- Customer purchase history.
- Total amount spent.
- Customer contact details.
- Customer-level payment tracking.

My recommendation is Option B, but without introducing marketing campaigns, loyalty programmes or messaging integrations.

Would you prefer A or B?

**My answer:** B.

---

## Question 12: How should suppliers be managed?

I recommend allowing business owners to:
- Add supplier names.
- Save phone numbers and contact details.
- Record supplier information against purchases.
- View purchase history for each supplier.

Should we also track how much money the business owes each supplier when purchases are made on credit?

For example, a business purchases ₦80,000 worth of packaging materials but pays only ₦50,000 initially.

This would mean Stockwise tracks the outstanding ₦30,000 supplier balance.

My recommendation is to support this only if supplier credit is important to your target businesses. It introduces additional financial tracking rules.

**My answer:** Yes, support this only if supplier credit is important to your target businesses.

### Question 12A: Should we include this basic supplier credit tracking in the MVP?

My recommendation is yes, because it helps business owners understand both their stock position and their financial obligations.

**My answer:** Yes.

---

## Question 13: What should the main dashboard display?

Here is my proposed dashboard:

**Stockwise — Dashboard concept**

Illustrative layout, not actual business data:
- Total sales: ₦450k.
- Total expenses: ₦120k.
- Outstanding payments: ₦35k.
- Low-stock products: 8.

**Additional dashboard sections**
- Recent sales.
- Recent expenses.
- Best-selling products.
- Stock overview.
- Sales trends.
- Outstanding customer balances.

Which of these would you want on the main dashboard?

You can approve the entire proposal or tell me what to remove or add.

**My answer:** This dashboard concept works with the added sidebar menus, and the dashboard concept should work for all businesses, not just baking business.

---

## Question 14: What financial reports should Stockwise provide?

My proposed MVP reports are:

1. **Sales report:** Total sales, number of transactions and sales trends.
2. **Expense report:** Total expenses grouped by category.
3. **Profit report:** Revenue, cost of goods sold, gross profit and net profit.
4. **Inventory report:** Available quantities, low-stock items and stock value.
5. **Customer report:** Customer purchases and outstanding balances.
6. **Supplier report:** Purchases and outstanding supplier balances.

Should all six be included in the MVP?

One important distinction: profit calculations need reliable product cost information. We will need to decide how Stockwise calculates product costs, particularly when purchase prices change over time. We'll address that before finalising the financial rules.

**My answer:** Yes.

---

## Question 15: What reporting periods should users have?

I recommend allowing users to filter reports by:
- Today.
- Yesterday.
- Last 7 days.
- Last 30 days.
- This month.
- Last month.
- Custom date range.

Would you like all these options?

**My answer:** Yes.

---

## Question 16: How should Stockwise calculate product costs?

Imagine Relish Oasis purchases flour twice:
- First purchase: 10 kg at ₦2,000 per kg.
- Second purchase: 10 kg at ₦2,500 per kg.

The business now has 20 kg of flour purchased at different prices.

There are three possible approaches:

### Option A — Manually maintained cost price

The business owner enters a product's cost price and updates it when necessary.

Simplest MVP. Easy to implement, but historical costs may become inaccurate when prices change.

### Option B — Weighted average cost

Stockwise calculates the average cost based on the quantities and prices of purchases.

Example: (₦20,000 + ₦25,000) ÷ 20 kg = ₦2,250 per kg.

My recommendation. More reliable profit calculations when purchase prices fluctuate, without requiring users to manage individual batches.

### Option C — Batch-based costing

Stockwise tracks individual purchase batches and the cost of stock sold from each batch.

More detailed, but introduces additional inventory complexity. Better suited to a later version unless a target business requires it.

Which approach would you prefer?

**My answer:** B.

---

## Question 17: What should Stockwise mean by profit?

I recommend distinguishing these four figures:

| Metric | Meaning |
|---|---|
| Revenue | Value of completed sales, excluding discounts. |
| Cost of goods sold | Cost of the inventory sold. |
| Gross profit | Revenue minus cost of goods sold. |
| Net profit | Gross profit minus recorded business expenses. |

For example:
- Sales revenue: ₦500,000.
- Cost of goods sold: ₦200,000.
- Gross profit: ₦300,000.
- Operating expenses: ₦100,000.
- Net profit: ₦200,000.

One important qualification: this is an operational profit estimate, not necessarily formal accounting profit. Taxes, depreciation, owner withdrawals and other accounting adjustments may not be included.

Should Stockwise use this calculation model?

**My answer:** Yes.

---

## Question 18: How should historical transactions behave?

Suppose a business owner records a sale today and later discovers that the selling price was incorrect.

I recommend:
- Allow editing transactions with a record of the changes.
- Allow cancellation or voiding rather than permanently deleting completed transactions.
- Automatically reverse the associated stock and financial effects when a transaction is cancelled.
- Preserve the original transaction date and maintain an audit history.

Should we adopt this approach?

**My answer:** Yes.

---

# Discovery — Part 7: Accounts and business setup

## Question 19: How should user accounts and businesses work?

Consider a business owner who operates both a fashion store and a cosmetics business.

There are two approaches:

### Option A — One account, one business

Each registered user can create only one business.

### Option B — One account, multiple businesses

A user can create and switch between multiple businesses from one account. Each business has its own inventory, sales, expenses, customers and suppliers.

My recommendation is Option A for the initial MVP. It keeps account management and data isolation simpler.

However, if managing multiple businesses is a common need among your target users, we should consider it now rather than redesigning the application later.

Which do you prefer?

**My answer:** A for the initial MVP.

---

## Question 20: What information should business onboarding collect?

My proposed setup:
- Business name.
- Business category.
- Business description (optional).
- Business phone number (optional).
- Business address (optional).
- Currency (NGN as the default).
- Business logo (optional).

Should we use these fields?

Also, should users be able to select a business category from predefined options and choose "Other" if theirs isn't listed?

**My answer:** Yes.

---

## Question 21: How should users register and log in?

My recommendation:
- Email and password registration.
- Email verification.
- Email and password login.
- Password reset through email.
- Secure logout.
- Session expiration.

Should we also support Google sign-in in the MVP, or keep authentication to email and password initially?

**My answer:** Keep authentication to email and password initially, and we can also support Google sign-in.

---

## Question 22: Should Stockwise support multiple staff members?

Imagine a business owner who wants an employee to record sales but doesn't want that employee accessing financial reports or changing business settings.

There are two approaches:

### Option A — Owner-only access

Only the registered business owner can access Stockwise.

### Option B — Owner and staff access

The owner can invite staff members and assign permissions.

My recommendation is Option A for the MVP. Staff accounts introduce role management, invitations and additional security requirements.

Would you agree?

**My answer:** Option A.

---

## Question 23: What should happen when a user wants to delete their account or business?

I recommend:
- Users can request account deletion.
- Stockwise asks for confirmation before deletion.
- Business data is permanently deleted after a clearly communicated retention or grace period, subject to applicable legal obligations.
- Users cannot access another business's records.
- Deleted transaction records are handled according to the agreed retention policy.

Should we support account deletion in the MVP?

**My answer:** Yes.

---

## Question 24: Should Stockwise include notifications?

My proposed MVP notifications are:
- Low-stock alerts.
- Successful sale confirmation.
- Successful stock purchase confirmation.
- Outstanding customer payment reminders.
- Outstanding supplier payment reminders.

I recommend in-app notifications first, with email, SMS and WhatsApp notifications considered later.

Would you want these in-app notifications?

**My answer:** Yes.

---

# Discovery — Part 9: Platform and usability

## Question 25: How should Stockwise work on mobile?

Although Stockwise starts as a web application, many Nigerian small business owners primarily use smartphones.

I recommend:
- Desktop: Full sidebar navigation and dashboard.
- Tablet: Adaptable sidebar and content layout.
- Mobile: Collapsible navigation or mobile navigation menu, with forms and tables adapted for smaller screens.

The application should work in mobile browsers without requiring a separate app installation.

Do you approve this approach?

**My answer:** Yes.

---

## Question 26: Should Stockwise work without an internet connection?

This is worth discussing because unreliable internet connectivity can affect business operations.

Two possibilities:

### Option A — Online only

Users need an internet connection to access and update their business records.

### Option B — Limited offline support

Users can record certain transactions offline, with changes synchronised when connectivity returns.

My recommendation is Option A for the initial MVP. Offline synchronisation introduces difficult issues around duplicate transactions, stock conflicts and financial consistency.

Would you agree?

**My answer:** Option A.

---

## Question 27: Should Stockwise support customer orders?

Consider a customer who orders a birthday cake from Relish Oasis today but wants delivery next week.

The order exists, but the sale may not yet be completed.

I recommend supporting basic order management:
- Create an order.
- Add one or multiple products.
- Record customer details.
- Set an order status.
- Record deposits or advance payments.
- Mark the order as completed when fulfilled.

Suggested statuses:
- Pending.
- Confirmed.
- Processing.
- Ready.
- Completed.
- Cancelled.

For businesses that don't need order processing, they can simply record direct sales.

Should we include this in the MVP?

**My answer:** Yes.

---

## Question 28: How should Stockwise handle returned or damaged products?

Examples:
- A customer returns a dress.
- A customer receives a damaged skincare product.
- A cake is damaged before delivery.
- Some ingredients expire or become unusable.

I recommend supporting two types of inventory adjustments:

### A. Stock adjustments
- Add stock.
- Remove stock.
- Record damaged or expired stock.
- Record reasons for adjustments.

### B. Sales returns
- Record a returned product against its original sale.
- Record the quantity returned.
- Decide whether the item goes back into available inventory.
- Record refunds where applicable.

Should both be included in the MVP?

**My answer:** Yes.

---

## Question 29: Should users be able to manually adjust stock?

For example, a business owner counts their physical inventory and discovers that Stockwise shows 30 items, but only 27 actually exist.

I recommend allowing manual stock corrections, but requiring:
- Product selection.
- Corrected quantity or adjustment amount.
- Reason for adjustment.
- Date of adjustment.

Every adjustment should create a stock movement record so the business owner can understand why quantities changed.

Do you approve?

**My answer:** Yes.

---

# Discovery — Part 11: Monetisation and business model

## Question 30: How should Stockwise make money?

There are three reasonable approaches:

### Option A — Freemium

Free basic access, with paid premium features or higher usage limits.

My recommendation. Allows small businesses to start using Stockwise without paying immediately. Revenue comes from users who need more capabilities.

### Option B — Subscription only

Users pay a monthly or annual subscription to use Stockwise.

Simpler monetisation structure, but creates a barrier for small businesses that are not yet ready to pay.

### Option C — Free with advertisements

Users access the application for free, while Stockwise generates revenue through advertising.

Avoids subscriptions but can compromise the experience and business trust.

Which model do you prefer?

If you choose freemium, we will need to decide which features are free and which are paid.

**My answer:** A — Freemium.

---

## Question 31: How should paid subscriptions work?

If Stockwise uses subscriptions, I recommend:
- Monthly subscription.
- Annual subscription.
- Pricing in Nigerian Naira.
- A free plan that doesn't expire.
- Paid features that unlock immediately after successful payment.
- Clear subscription status and renewal dates.

We can decide exact prices later, but I need to know whether you want subscriptions in the MVP or prefer to launch with free access and introduce payments later.

**My answer:** Yes.

---

# Discovery — Part 12: Data management

## Question 32: Should users be able to export their business records?

For example, a business owner may want to download:
- Inventory records.
- Sales reports.
- Expense reports.
- Customer records.
- Supplier records.

I recommend CSV and PDF exports for relevant reports and records.

This is useful for record keeping and reduces the risk of users feeling locked into Stockwise.

Should we include data export in the MVP?

**My answer:** Yes.

---

## Question 33: When should Stockwise deduct inventory for customer orders?

Consider this example:

A customer orders 2 cakes for delivery next Saturday and pays a 50% deposit today.

There are three approaches:

### Option A — Deduct stock immediately when an order is confirmed

The stock becomes unavailable as soon as the business accepts the order.

### Option B — Deduct stock when the order is completed

Stock remains available until the business marks the order as completed.

### Option C — Reserve stock when confirmed, deduct when completed

Stockwise separates available stock from reserved stock.

For example:
- Physical stock: 10 cakes.
- Reserved: 2 cakes.
- Available to sell: 8 cakes.

When the order is completed, the reserved quantity becomes a completed stock deduction.

My recommendation: Option C.

It prevents businesses from accidentally selling products that have already been promised to customers, without prematurely treating the order as a completed sale.

Would you approve Option C?

**My answer:** C.

---

## Question 34: How should Stockwise handle the free and paid plans?

I recommend protecting the core business management experience.

My proposed structure:

| Capability | Free | Premium |
|---|---|---|
| Inventory management | Included | Included |
| Sales recording | Included | Included |
| Expense tracking | Included | Included |
| Basic dashboard | Included | Included |
| Basic reports | Included | Included |
| Customer and supplier management | Included | Included |
| Orders | Included | Included |
| Advanced analytics | Limited | Included |
| CSV/PDF exports | Limited | Included |
| Higher inventory limits | No | Yes |

The important point is that free users should be able to run their basic business operations without being forced to subscribe.

Would you prefer this approach, or would you rather have transaction limits, product limits or another restriction on the free plan?

We don't need to decide subscription prices yet.

**My answer:** Yes.

---

## Question 35: Which payment provider should Stockwise use for subscriptions?

This is separate from the payment methods business owners use to record customer sales.

For collecting Stockwise subscription payments, possible options include:
- Paystack.
- Flutterwave.
- Another provider.
- Leave the provider undecided until technical evaluation.

My recommendation is to keep the payment provider decision open until we compare fees, recurring billing support, reliability and integration requirements.

Would you agree?

**My answer:** Yes.

---

# Discovery — Part 14: Final business configuration

## Question 36: Should businesses be able to create their own product categories?

For example:

A bakery might create:
- Cakes.
- Pastries.
- Ingredients.
- Packaging.

A fashion vendor might create:
- Men's clothing.
- Women's clothing.
- Footwear.
- Accessories.

I recommend providing default categories and allowing users to create, rename and organise their own categories.

Should we include this?

**My answer:** Yes.

---

## Question 37: Should Stockwise track expiry dates and product batches?

This is especially relevant to cosmetics, skincare, food and some retail products.

For example, a cosmetics seller may have 30 bottles of lotion, but 10 expire in December.

There are two options:
- **Option A:** Basic inventory quantities only. No expiry or batch tracking.
- **Option B:** Optional batch and expiry tracking for products that need it.

My recommendation is Option A for the MVP unless your initial target businesses have a strong need for batch-level tracking. It adds complexity to stock deductions and returns.

Which do you prefer?

**My answer:** A.

---

## Question 38: Should Stockwise include AI features?

There are two reasonable approaches:

### Option A — No AI in the MVP

Stockwise focuses on accurate inventory, sales, expenses, orders and financial reporting.

AI-powered business insights can come later.

### Option B — AI business assistant

Users can ask questions such as:
- Which products sold the most this month?
- Which products are running low?
- How much did I spend on inventory?
- What was my estimated profit last month?

My recommendation is Option A.

The most important thing initially is accurate business data. AI-generated insights are only useful when the underlying records are reliable.

Which do you prefer?

**My answer:** A.

---

## Question 39: How should new businesses add their existing inventory?

Imagine someone has been running a fashion business for three years and decides to start using Stockwise.

They already have 150 products.

Should they:

### Option A

Add products individually through the application.

### Option B

Add products individually or upload a CSV spreadsheet containing their existing inventory.

My recommendation is Option B. CSV import can save significant time for businesses with existing records.

We can exclude complex migrations from other inventory platforms.

**My answer:** B.

---

## Question 40: Should Stockwise have a business activity history?

For example, a business owner should be able to see:
- 10 products added.
- 20 units of flour purchased.
- 2 cakes sold.
- 5 units of stock adjusted.
- A customer payment received.
- A supplier payment made.

This is different from the transaction list. It provides a chronological record of important business activities.

I recommend including a basic activity history in the MVP, especially because we are allowing transaction edits and stock adjustments.

Would you approve?

**My answer:** Yes.

---

## Question 41: How should Stockwise handle products that are out of stock when customers place orders?

This follows from your decision on order reservations.

Consider a customer ordering 10 dresses when the business only has 6 available.

Possible approaches:
- **Option A:** Prevent the order from being confirmed until sufficient stock exists.
- **Option B:** Allow the business owner to confirm the order and mark it as a backorder, with the outstanding quantity fulfilled after restocking.
- **Option C:** Allow the business owner to override stock availability and proceed with a warning.

My recommendation is Option A for the MVP. It protects stock accuracy and avoids promising products the business cannot currently fulfil.

Which would you choose?

**My answer:** A.

---

## Question 42: Should Stockwise support multiple currencies?

Since Nigeria is the initial target market, I recommend using NGN as the only supported currency in the MVP.

Businesses can still enter prices in naira, and reports will use the same currency.

Multi-currency support can come later if Stockwise expands internationally.

Do you agree?

**My answer:** Yes.

---

# Discovery — Part 16: Development and launch constraints

## Question 43: What is the intended initial launch audience?

Should we plan Stockwise for:
- A small closed test with approximately 20–50 business owners.
- A public launch available to any Nigerian small business.
- A gradual rollout: test with 20–50 businesses first, then launch publicly.

My recommendation is the gradual rollout. It gives us an opportunity to discover problems with stock calculations, financial reports and actual business workflows before a wider launch.

**My answer:** A gradual rollout: test with 20–50 businesses first, then launch publicly.

---

## Question 44: Confirm the technical direction

From your earlier technical requirements, I have:

| Technology | Proposed role |
|---|---|
| Next.js | Web application framework |
| TypeScript | Application programming language |
| Prisma | Database ORM |
| PostgreSQL | Database |
| Gemini | AI provider, if AI is introduced later |
| Antigravity IDE | Development environment |

Are these still the intended choices?

Also, should we retain Gemini as a future integration possibility without including AI functionality in the MVP?

**My answer:** Yes.

---

## Question 45: Do you have a preferred development or operating budget?

I don't need an exact figure if you haven't established one.

I mainly want to know whether we should optimise the initial architecture for:
- Lowest practical operating costs.
- Balanced cost and scalability.
- Scalability from the beginning, even if it costs more.

My recommendation is balanced cost and scalability, avoiding unnecessary infrastructure for an initial small-business product.

**My answer:** Balanced cost and scalability.

---

## Question 46: How should businesses enter their opening inventory?

When a business first registers, it may already have existing stock.

For example, a fashion vendor already has:
- 15 dresses.
- 20 shirts.
- 8 pairs of shoes.

I recommend allowing users to enter opening stock quantities and their estimated purchase costs when creating products.

This should establish their starting inventory without creating fake purchase or sales transactions.

Should we support this?

**My answer:** Yes.

---

## Question 47: How should inventory purchases and expenses be treated?

This is an important financial distinction.

Suppose Relish Oasis purchases ₦100,000 worth of flour.

That ₦100,000 should increase inventory value. It should not immediately be treated as an operating expense.

When some of that flour is used to produce products and those products are sold, the relevant inventory cost contributes to the cost of goods sold.

Other expenses, such as electricity, transportation and rent, are recorded separately.

**My recommendation:** Keep inventory purchases and operating expenses separate throughout Stockwise.

Do you approve?

**My answer:** Yes.

---

## Question 48: How should partial payments work?

Consider a customer who buys products worth ₦100,000.

They pay:
- ₦40,000 initially.
- ₦30,000 the following day.
- ₦30,000 three days later.

I recommend allowing multiple payment records against one sale or order.

The system should:
- Maintain the original transaction amount.
- Record each payment separately.
- Calculate the outstanding balance.
- Update the payment status automatically.
- Maintain payment history.

The same approach should apply to supplier payments.

Should we support this?

**My answer:** Yes.

---

## Question 49: What should happen when an order is cancelled?

Remember that confirmed orders reserve stock.

I recommend the following:
- Cancelled orders release their reserved stock.
- Payments already received remain recorded.
- Any refund is recorded as a separate financial transaction.
- The order retains its history.
- The system does not silently delete the original transaction.

Would you approve this approach?

**My answer:** Yes.

---

# Discovery — Part 18: Subscription and product boundaries

## Question 50: Should the free plan have product and transaction limits?

I recommend starting with reasonable limits rather than restricting essential business operations.

For example:

| Capability | Free | Premium |
|---|---|---|
| Product records | Limited | Higher limit |
| Sales transactions | Unlimited | Unlimited |
| Expense records | Unlimited | Unlimited |
| Basic reports | Included | Included |
| Advanced analytics | Excluded | Included |
| CSV/PDF exports | Limited | Included |

This is only a proposed structure. We can decide exact limits and prices after testing.

Would you prefer this structure?

**My answer:** Yes.

---

## Question 51: Should users be able to customise their dashboard?

For example, a fashion vendor may care more about sales and low-stock products, while a bakery owner may want recent orders and expenses prominently displayed.

Two approaches:
- **A:** One standard dashboard for everyone.
- **B:** One standard dashboard with configurable widgets that users can show, hide or rearrange.

My recommendation is A for the MVP, with the same dashboard layout across businesses. We can personalise it later using actual user feedback.

Which do you prefer?

**My answer:** A.

---

## Question 52: How should sales returns affect inventory?

Suppose a customer returns a dress worth ₦25,000.

There are two possible situations:
- The dress is in good condition and can be resold.
- The dress is damaged and cannot be resold.

I recommend allowing the business owner to select the condition of returned products:
- Return to available stock.
- Mark as damaged/unavailable.
- Record the refund amount.
- Link the return to the original sale.

Should we use this approach?

**My answer:** Yes.

---

## Question 53: How should product prices work?

A product can have two important prices:
- **Cost price:** How much the business spends to acquire or produce the product.
- **Selling price:** How much the business charges customers.

I recommend:
1. Each product has a default selling price.
2. Users can change the selling price when recording an individual sale.
3. Changing a product's current selling price does not change historical sales.
4. Weighted average cost is recalculated as inventory is purchased.
5. Historical sales retain the cost information used when they were recorded.

Would you approve these rules?

**My answer:** Yes.

---

## Question 54: Should Stockwise support discounts?

I previously included discounts in the sales module.

I recommend supporting:
- Fixed amount discounts.
- Percentage discounts.
- Discounts on individual products.
- Discounts on the entire sale.

The system should calculate the final payable amount before recording payment.

Should all four discount options be included?

**My answer:** Yes.

---

## Question 55: What should happen when a product is deleted?

Imagine a business owner wants to remove a product that has already appeared in 30 sales transactions.

I recommend:
- Products without transaction history can be deleted.
- Products with transaction history cannot be permanently deleted.
- Users can archive products instead.
- Archived products remain visible in historical records but cannot be selected for new sales or purchases.

Should we adopt this approach?

**My answer:** Yes.

---

## Question 56: Should Stockwise maintain a stock movement history for every product?

For example:

| Date | Activity | Quantity change |
|---|---|---:|
| Nov 20 | Opening stock | +20 |
| Nov 21 | Purchase | +15 |
| Nov 22 | Sale | -5 |
| Nov 23 | Manual adjustment | -2 |
| Nov 24 | Reserved for order | -3 |
| Nov 25 | Order completed | -3 from reserved |

I recommend this because it makes stock discrepancies easier to investigate.

Users should be able to open a product and see where its current quantity came from.

Should we include this?

**My answer:** Yes.

---

# Discovery — Part 20: MVP boundaries and launch

## Question 57: Should Stockwise include an onboarding checklist?

After registering, users could see a checklist such as:
- Create business profile.
- Add first product.
- Set opening stock.
- Add a supplier.
- Record first purchase.
- Record first sale.

The checklist would help new users understand how to start using Stockwise.

My recommendation is yes, but it should not prevent users from accessing other parts of the application.

Would you like this?

**My answer:** Yes.

---

## Question 58: Should Stockwise include demo/sample data?

New users may register and see an empty dashboard.

I recommend:
- An empty dashboard with clear instructions.
- An option to explore a demo business with sample products and transactions.
- A way to exit the demo without affecting actual business records.

This could help during onboarding and your initial testing with 20–50 businesses.

Should we include a demo mode in the MVP?

**My answer:** Yes.

---

## Question 59: How should we handle subscription limits initially?

We have agreed on a freemium model, but exact limits are not yet established.

My recommendation:
- Define free and premium plan capabilities in the PRD.
- Leave exact product limits and subscription prices configurable.
- Validate appropriate limits during the 20–50-business pilot.
- Avoid locking in pricing before understanding actual usage.

Do you agree?

**My answer:** Yes.

---

## Question 60: How should Stockwise handle production?

Consider Relish Oasis:

A baker has:
- 10 kg of flour.
- 5 kg of sugar.
- 20 cake boxes.
- 3 finished cakes.

The baker produces 5 additional cakes.

Since we've excluded automatic recipe-based deductions, I recommend introducing a simple **Stock Adjustment / Production Entry** workflow.

The business owner can:
1. Select the finished product.
2. Enter the quantity produced.
3. Record the raw materials used through separate stock adjustments.
4. Save the production activity.

This increases finished-product inventory and reduces raw-material inventory through manually recorded movements.

It does not require recipe configuration.

Would you want this production workflow in the MVP, or should users simply adjust the relevant stock quantities manually without a separate production entry?

**My answer:** Yes.

---

## Question 61: Should Stockwise support unit conversions?

Consider a cosmetics seller who:
- Purchases 1 carton of 12 bottles.
- Sells individual bottles.

Or a baker who:
- Purchases 5 kg of flour.
- Uses flour in grams.

There are two approaches:

### Option A — Same unit throughout

Users must record purchases, sales and adjustments using the same unit assigned to a product.

### Option B — Unit conversions

Users can define conversions, such as:
- 1 carton = 12 pieces.
- 1 kg = 1,000 g.
- 1 litre = 1,000 ml.

My recommendation: Option B, but with predefined and user-configurable conversion relationships. This is more useful across business categories.

Would you approve unit conversions in the MVP?

**My answer:** B.

---

## Question 62: Should Stockwise support multiple payment methods for one transaction?

For example, a customer pays ₦100,000 using:
- ₦60,000 bank transfer.
- ₦40,000 cash.

I recommend allowing multiple payment records against a single sale or order, each with its own amount, payment method and date.

The same should apply to supplier payments.

Would you want this?

**My answer:** Yes.

---

## Question 63: How should Stockwise calculate the cost of finished products created through production entries?

I recommend Option A for the MVP.

- **Option A — Manual production cost:** The business owner enters the total production cost or unit cost when recording production.
- **Option B — Automatic production costing:** Stockwise calculates production costs from the quantities and weighted average costs of raw materials consumed. This requires more detailed production inputs and costing rules.

My recommendation is Option A. It keeps production management useful without introducing a full manufacturing system.

Which do you prefer?

**My answer:** A.

---

## End of discovery record
