**1. Quote one line from your PRD that, if deleted, would force the agent to guess. What would it guess?**

**PRD line:**

“An unresolved decision must not be silently treated as an approved product rule.”

— *Stockwise PRD v0.2, Document Authority section.* 

Stockwise_PRD_Harmonised(3).md

**If this line were deleted, the agent might assume that a proposed or pending decision is already approved and implement it as a confirmed requirement.**

For example, it might decide how damaged or missing stock should be treated without asking you, then build inventory calculations around that assumption.

**Why this line matters:** It prevents the agent from turning uncertainty into product policy. It tells the agent when to stop, refer to the Open Questions and Release Gates, and seek your approval rather than guess.

2. **&#xA0;Quote your user journey and your user flow. Explain the difference using your own app.**

For Stockwise, I’ll use the **Record a Sale** journey from the PRD.

## 1. User journey

A user journey describes the bigger picture of how someone uses a product to achieve a goal. It focuses on the user’s goal and the overall experience.

**Direct quote from Stockwise PRD v0.2, Section 2.5, Journey D — Record a Sale:**

1. User creates a sale.
2. User adds one or more products/variations.
3. User enters quantities and confirms or overrides transaction prices.
4. User applies optional line or sale discounts.
5. User optionally selects a customer.
6. User records one or more payment entries.
7. User reviews the total and saves the sale.
8. Stockwise validates available stock, records the sale, deducts stock and updates balances.

**Expected outcome:** One completed sale and linked stock and payment records.

## 2. User flow

A user flow translates that journey into the specific screens, actions and decisions the user takes to complete the task.

Dashboard

    ↓

Select Sales

    ↓

Sales List

    ↓

Click "New Sale"

    ↓

Add Products

    ↓

Enter Quantities

    ↓

Confirm or Override Prices

    ↓

Apply Discount (Optional)

    ↓

Select Customer (Optional)

    ↓

Record Payment

    ↓

Review Sale Summary

    ↓

Click "Save Sale"

    ↓

Is Stock Available?

    ├── No → Show Error → Adjust Quantity

    │                       ↓

    │                  Review Again

    │

    └── Yes → Save Sale

                  ↓

             Deduct Stock

                  ↓

             Update Balances

                  ↓

             Show Success

                  ↓

             Sale Details





## 3. What’s the difference?

| **User journey**                      | **User flow**                              |
| ------------------------------------- | ------------------------------------------ |
| Describes the overall experience.     | Describes the specific steps taken.        |
| Focuses on the user’s goal.           | Focuses on actions, screens and decisions. |
| Shows what the user wants to achieve. | Shows how the user achieves it.            |
| Broader and more experience-oriented. | More detailed and interaction-oriented.    |

### Simple way to remember

- **User journey:** A business owner wants to record a sale, receive payment and keep inventory accurate.
- **User flow:** Dashboard → Sales → New Sale → Add Products → Payment → Review → Save → Confirmation.

**In Stockwise:** The user journey helps us understand what business owners need to accomplish. The user flow helps us design the screens and interactions that allow them to accomplish it.

Both are important. A good user journey without a clear user flow can leave users confused, while a good user flow that ignores the journey can make the wrong task easy to complete.



**3. Pick one must have feature. Quote its done when condition. How would you check it is truly done?**

I’ll choose **Feature C1 — Product Creation** because it is a Must Have feature and one of the foundations of Stockwise.

### 1. Exact quote from the PRD

**Module C — Product and Inventory Management, C1: Product Creation**

**Done when:** A valid product is created for the correct business; invalid negative quantities and prices are rejected. 

*Stockwise_PRD_Harmonised(3).md*

### 2. How I would check that it is truly done

I would test it using the following scenarios:

  -----------------------------------------------------------------------
  Test                    Action                  Expected result
  ----------------------- ----------------------- -----------------------
  Valid product           Create a product with a Product is created
                          name, inventory type    successfully.
                          and measurement unit.   

  Correct business        Create a product while  Product belongs to that
                          logged in to a business business.
                          account.                

  Negative quantity       Enter a negative        System rejects the
                          opening quantity.       value and does not
                                                  create the product.

  Negative cost           Enter a negative cost   System rejects the
                          price.                  value.

  Negative selling price  Enter a negative        System rejects the
                          selling price.          value.

  Persistence             Create a product, leave Product is still
                          the page and return.    visible in the
                                                  inventory list.

  Business isolation      Log in as another       The first owner's
                          business owner and      product is not visible.
                          check the inventory.    
  -----------------------------------------------------------------------


### What would convince me it is actually done?

I would want three things:

1. **Functional verification:** All the test scenarios above pass.
2. **Data verification:** The saved product persists and is associated with the correct business, not just displayed temporarily on the screen.
3. **Regression testing:** Existing product records and other business data remain unaffected when a new product is created.

I would also test the validation on the server, not just the form. Otherwise, someone could bypass the interface and submit invalid values directly.

**My conclusion:** I would only mark Product Creation as complete when valid products can be saved and retrieved, invalid negative values are rejected, and business data remains properly isolated. A screen that looks finished is not proof that the feature works.

**4 Name two things you kept out of your PRD on purpose. Where does each one live instead, and why?**

I deliberately kept technical implementation details out of the Stockwise PRD because the PRD should explain **what the product must do**, not dictate every detail of how developers build it.

Two examples are:

### 1. Database schema and SQL

- **Where it lives instead:** Technical implementation documentation and the Prisma project configuration.
- **Why:** The PRD defines the data and behaviour Stockwise needs, but the database schema and SQL are engineering decisions. Keeping them separate allows developers to design and modify the database without turning every technical change into a product requirements change.

### 2. Coding-agent instructions and development workflow

- **Where it lives instead:** `AGENTS.md`.
- **Why:** AGENTS.md guides the coding agent on the approved technology stack, package manager, coding standards, testing practices and development permissions. These are implementation instructions, not product requirements.

### The distinction

  -----------------------------------------------------------------------
  Document                            Main responsibility
  ----------------------------------- -----------------------------------
  PRD                                 What Stockwise should do and why.

  AGENTS.md                           How the coding agent should
                                      approach implementation.

  Technical implementation            How the system's technical
  documentation                       components are structured.
  -----------------------------------------------------------------------

**My reasoning:** I separated these responsibilities to prevent duplication, conflicting instructions and unnecessary maintenance. The PRD remains the source of truth for product behaviour, while technical documents guide implementation.

This is also consistent with Stockwise PRD Section 9, *Implementation Boundary*. 

*Stockwise_PRD_Harmonised(3).md*


**5. Quote your migration rule and your Git rule from agent.md. What could go wrong for your users without each one?**

Here are the two rules from the current `Stockwise_AGENTS_Harmonised(3).md` file and what could happen to Stockwise users without them.

### 1. Database migration rule

**Exact quote — Section 2: Technical Environment**

Use Prisma Migrate for schema changes. Inspect the configured Prisma setup before running migration commands. 

Stockwise_AGENTS_Harmonised(3).md

**What could go wrong without it?**

A developer or AI agent might change the database structure incorrectly or run migrations without checking the existing configuration.

For Stockwise users, this could mean:

- Product or inventory records becoming inaccessible.
- Sales and purchase records being affected by incompatible database changes.
- Data loss if a destructive migration is executed carelessly.
- The application failing when it tries to read or save records.

**Why it matters:** Stockwise stores important business and financial records. Database changes must be controlled to protect those records.

### 2. Git rule

**Exact quote — Section 4: Agent Boundaries and Permissions**

Never commit, push, publish, or deploy to a remote destination without the founder’s explicit permission for that action. 

Stockwise_AGENTS_Harmonised(3).md

**What could go wrong without it?**

An AI agent could push unfinished or untested code to GitHub without your approval.

For Stockwise users, this could mean:

- Bugs reaching the deployed application.
- Incomplete features affecting business operations.
- Sensitive information accidentally being published.
- Changes breaking existing functionality.

**Why it matters:** You must remain in control of what changes enter the shared repository and what eventually reaches users.

### The bigger lesson

Both rules protect user trust, but in different ways:

  -----------------------------------------------------------------------
  Rule                                What it protects
  ----------------------------------- -----------------------------------
  Migration rule                      Users' business data and database
                                      integrity.

  Git rule                            Users from unauthorised or
                                      unreviewed code changes reaching
                                      the product.
  -----------------------------------------------------------------------

**My takeaway:** A coding agent should not have unrestricted power over a product that stores people’s business records. It needs clear technical boundaries and permission rules.



**6. Name one conflict your conflict audit found. Which file owns that topic now, and why that file**?

One conflict found was the **missing-script approval rule** in the original AGENTS.md.

It stated:

“If a required script is missing, explain the gap and ask before adding or changing scripts.”

**Why this was a problem:** It was too restrictive. The coding agent could stop and ask for permission even when adding a normal script was necessary to complete an approved task, such as project setup.

**Which file owns it now?** `AGENTS.md`.

**Why?** This is an instruction about how the coding agent should behave during development, not a product requirement. AGENTS.md owns engineering workflow and agent permissions.

**What changed?** The rule was refined: the agent should inspect existing scripts first. It can add a necessary script when it falls within the approved task, but must seek approval before replacing existing scripts, materially changing their behaviour, or making unrelated configuration changes.

The goal was to give the agent enough freedom to do normal development work without removing important approval safeguards.

**7. Pick one skill. Explain its load when and skip when lines. What happens to your tokens if those lines are removed?**

I’ll use the **`inventory-stock-lifecycle`** skill.

### 1. Load When

“Load When: Manual. Load for tasks involving products, inventory quantities, stock states, reservations, adjustments, movements, units, or low-stock behavior.”

This tells the agent when the skill is relevant. For example, if I ask it to build product creation, stock adjustment or low-stock functionality, it should load this skill.

### 2. Skip When

“Skip When: The task has no product, stock, reservation, movement, unit, adjustment or low-stock effect. For purchase, sale, order or production work that changes stock, load this skill alongside `transaction-lifecycle`.”

This prevents the agent from loading the skill for unrelated tasks. However, it also makes an important distinction: when a transaction changes stock, both the transaction and inventory skills are needed.

### 3. What happens to my tokens if those lines are removed?

The agent may load the skill unnecessarily for unrelated tasks or fail to load it when it is needed.

Both situations waste tokens:

- **Unnecessary loading:** The agent reads instructions it doesn’t need, consuming more context tokens.
- **Missing loading:** The agent may implement inventory-related work without the necessary guidance, leading to mistakes and potentially expensive rework.

**The bigger lesson:** Skills should load only when relevant. The Load When and Skip When instructions help control how much project context the AI reads, saving tokens while reducing the risk of missing important implementation rules. 


**8. Describe the non-happy path your sensitive skill handles. Walk through what the user sees**

I’ll use the **`business-data-security`** skill, which is the sensitive skill because it protects users’ accounts and private business information.

### Non-happy path: Unauthorised business access

Imagine a Stockwise user is logged into their own account but tries to open another business owner’s sales record using a copied or manually changed record link.

Here is what should happen:

**1. User attempts access**

The user opens a link to a record that belongs to another business.

**2. Stockwise checks permission**

The server checks the authenticated user’s identity and verifies which business owns the requested record.

It does not trust the business ID or record ID supplied by the browser.

**3. Access is rejected**

Because the user does not own that record:

- The request is rejected.
- No private business information is returned.
- The system does not reveal whether another business’s record exists.

**4. What the user sees**

The user sees a safe error message indicating that access is unavailable. The private record is not displayed.

The skill does not prescribe an exact error-message sentence or screen design, so I wouldn’t invent one as an approved requirement.

**5. Recovery**

The user returns to their own business workspace and accesses their own records.

### Another non-happy path: Expired session

If a user’s session expires while using Stockwise:

1. They attempt to open a protected page.
2. Stockwise denies access.
3. The user is redirected to authentication.
4. No protected information is displayed.
5. The user logs in again to continue.

This is covered by PRD edge case EC-032. 

Pasted text(20261127-055658).txt

### Why this skill matters

A security failure is not just a technical error. It could expose one business owner’s sales, customers, suppliers or financial records to another person.

The skill therefore requires server-side permission checks and tests proving that users can access their own business data but cannot access another business’s data.

**The key lesson:** Stockwise must protect users’ information even when someone deliberately tries to bypass the normal interface.


**9 Why is agent.md in the root folder and not in docs?**

`AGENTS.md` is placed in the **project root folder** because it contains instructions that guide the AI coding agent across the entire project.

There are three main reasons:

1. **Visibility and discoverability:** The agent can find the instructions immediately when it opens the project, without having to search inside another folder.
2. **Project-wide authority:** AGENTS.md governs the agent’s behaviour across the project, including technical decisions, coding standards, security, permissions, testing and workflow.
3. **Clear separation of responsibilities:** The `docs/` folder holds supporting project documentation, such as the PRD. AGENTS.md is an instruction file that tells the agent how to work with those documents and the codebase.

The exact folder structure can vary, but AGENTS.md belongs at the root so the coding agent can discover the project-wide instructions easily.

**The key distinction:**

- `AGENTS.md` tells the AI agent **how to work**.
- `docs/PRD.md` tells the AI agent **what to build and why**.

Moving AGENTS.md into `docs/` could make it less discoverable to tools that look for project instructions at the root.



**10. Use the tailor shop analogy. In your project, what is the customer's order, what are the shop rules, and what is one sewing recipe?**

A customer comes into the shop, explains what they want, and the tailor makes it. The tailor also follows shop rules and uses specific sewing techniques to get the work done.

Here’s how that translates to Stockwise:

### 1. The customer’s order = PRD.md

The customer tells the tailor what they want.

For Stockwise, the PRD is the customer’s order. It explains what we are building and what the product must do.

For example:

- Business owners should be able to create products.
- They should be able to record purchases and sales.
- Stock quantities should update when sales are completed.
- They should be able to track payments and expenses.

The PRD also defines how each feature should behave and when it is considered complete.

### 2. The shop rules = AGENTS.md

The tailor must follow the shop’s rules while working.

For Stockwise, AGENTS.md contains the rules the AI coding agent must follow.

For example:

- Use Next.js and TypeScript.
- Follow the approved technical stack.
- Inspect existing code before making changes.
- Test implementations before claiming they are complete.
- Ask permission before destructive operations.
- Never deploy or push code without my permission.

These rules control how the agent works.

### 3. A sewing recipe = SKILL.md

A sewing recipe gives the tailor specific instructions for completing a particular task.

For Stockwise, a skill provides focused instructions for implementing a particular area of the application.

For example, `inventory-stock-lifecycle` explains how the agent should approach:

- Product and variation management.
- Stock quantities and movements.
- Stock adjustments.
- Reservations.
- Low-stock calculations.
- Inventory-related testing.

It also explains when to load the skill and when to skip it.

### The relationship

| **Tailoring shop** | **Stockwise**       |
| ------------------ | ------------------- |
| Customer’s order   | PRD.md              |
| Shop rules         | AGENTS.md           |
| Sewing recipe      | SKILL.md            |
| Finished garment   | Working application |

**The main lesson:** The PRD tells the agent what to build, AGENTS.md tells it the rules to follow, and skills give it specialised instructions for doing particular jobs.
All three work together, but they have different responsibilities.



**11. Name one decision where you chose differently from what the Al suggested. Why did you choose that?**

One decision was choosing **pnpm as the package manager for Stockwise**.

During the AGENTS.md discovery process, the AI presented different options, including npm, pnpm and Yarn, and offered to recommend one.

I chose **pnpm** instead of simply accepting the AI’s recommendation.

**Why I chose it:** I wanted to make an independent technical decision for my project rather than let the AI make every decision on my behalf. I wanted the package manager to be explicitly agreed upon and documented in AGENTS.md so the coding agent would follow that choice instead of switching between package managers.

**What I learned:** AI can recommend options, but I am still responsible for making and approving the technical decisions for my project.



**12. Compare your idea note from Step 1 with your final PRD. Name two things that changed and why.**

Two major things changed between my original idea note and the final PRD:

**1. The product scope became broader and more structured.**

In my original idea, I focused mainly on managing ingredients, packaging materials, finished products, orders, sales and expenses, using my experience running Relish Oasis as the starting point.

In the final PRD, Stockwise evolved into a business management application for different product-based businesses, not just bakers. It now covers connected workflows such as product and inventory management, purchases, suppliers, sales, customers, payments, orders, production, stock adjustments and reports.

**Why it changed:** I wanted Stockwise to solve a wider problem for Nigerian small business owners while ensuring that businesses in different categories could use one common system.

**2. The requirements became more specific, with clearer boundaries.**

My original note described what Stockwise should help users manage, but it did not explain exactly how those activities should work. The final PRD defines specific user journeys, functional requirements, business rules and acceptance criteria. For example, it distinguishes physical stock, reserved stock, damaged stock and available-to-sell stock. It also identifies features excluded from the MVP, such as AI, offline transactions and recipe-based automated production.

**Why it changed:** I needed to reduce ambiguity so that developers and AI coding agents would not have to guess how important features should behave or build features outside the agreed MVP scope.

**Overall:** My original idea explained the problem I wanted to solve. The final PRD transformed that idea into a more structured and testable product specification.


