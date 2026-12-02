Stockwise is a planned responsive web application for small product-based businesses in Nigeria (such as food/pastry vendors, fashion vendors, cosmetics/skincare sellers, and small retail shops). Its goal is to replace fragmented notebooks, spreadsheets, and WhatsApp tracking with a single workspace for managing products, inventory, purchases, sales, customer orders, payments, expenses, and financial reporting (primary currency: NGN).

Current Workspace State

There is no application source code yet—the workspace currently contains product specifications, audit docs, engineering guidelines, and domain skills:

Product Requirements: Stockwise_PRD_Harmonised.md — MVP v1.0 specification (status: harmonised revised audit draft; some founder decisions still pending).
Engineering & Agent Guidelines: Stockwise_AGENTS_Harmonised.md — Defines the planned tech stack and standards:
App: Next.js + TypeScript, Tailwind CSS, Lucide React, React Hook Form + Zod
Data & Auth: Prisma 7 + PostgreSQL (Postgres.app locally, Neon in deployment), Better Auth (email/password + Google sign-in)
Testing & Quality: Vitest, Playwright, ESLint, Prettier
Hosting: Vercel
Domain Skills (.agents/skills/): Six Stockwise-specific agent skill definitions covering:
business-data-security
costing-financial-reporting
csv-data-import-export
inventory-stock-lifecycle
responsive-accessible-ui
transaction-lifecycle
Additional Docs: stockwise-idea.md and an audit/ folder under docs/.

No — Stockwise cannot be built completely right now. While the product specification and engineering rules are well-documented, several explicit founder decisions, project scaffolding, and environment/design assets are missing or gated before implementation can proceed.

1. Unresolved Founder Decisions & Release Gates (Product Blockers)

Both Stockwise_AGENTS_Harmonised.md (Section 4) and Stockwise_PRD_Harmonised.md (Sections 12–13) explicitly prohibit guessing or implementing features blocked by unapproved decisions:

Gate A — Core Inventory, Purchasing & Sales:
Stock state model (distinguishing physically held damaged stock vs. missing/lost quantities)
Unit conversion precision (OQ-009) and financial precision
Duplicate transaction prevention and correction/reversal rules
Purchase inventory-cost basis (ancillary costs & rounding) and unassigned supplier payables
Gate B — Production & Profit:
Production cost input method (OQ-006) and mixed purchased/produced valuation (OQ-007)
Damaged/unavailable stock valuation (OQ-015), missing-cost behavior, return-cost restoration (OQ-008), and discount allocation
Gate C — Orders & Payments:
Order status transition matrix, whole-order vs. partial fulfilment (OQ-011), cancelled deposit treatment (OQ-010), and refund/customer-credit rules
Gates D–H — Auth, CSV, Notifications, Account Deletion & Launch:
Email verification & session expiry (OQ-005)
CSV import duplicate-matching/partial-import policy and export scope (Gate F)
Optional notification rules (Gate G)
Account deletion & data retention policy (OQ-004 / Gate H)
Free-plan limits, premium pricing, and subscription payment provider (OQ-001–OQ-003 / Gate E)
2. Missing Codebase Scaffolding & Design System
No app code or config exists yet: There is no package.json, Next.js app, Prisma schema, or test setup in the workspace.
Folder structure ownership: Stockwise_AGENTS_Harmonised.md (Section 2) specifies: "The founder will arrange the project folders manually. Do not create, rename, or impose a folder structure without being asked."
Design system: The stack requires "Tailwind CSS implemented through the founder's Stockwise design system" and a "project-owned component system", neither of which is in the repository yet.
3. Missing Environment & Service Configuration
No .env.local or .env.example exists yet for:
Local PostgreSQL 18.7 / Neon PostgreSQL connection strings
Better Auth secrets and Google OAuth credentials (for Google sign-in)
Any email/notification or subscription payment provider credentials
4. Minor Documentation Naming Mismatch
Stockwise_AGENTS_Harmonised.md references AGENTS.md and docs/PRD.md, whereas the files currently in the repo are named Stockwise_AGENTS_Harmonised.md and docs/Stockwise_PRD_Harmonised.md.
What we can do next
Approve the Gate A–C & Auth (OQ-005) decisions in the PRD (even if you just confirm the PRD's recommended options).
Authorize project scaffolding (or create your preferred folder layout) and provide/confirm the design system tokens so we can initialize Next.js, Prisma 7, Better Auth, and Vitest/Playwright incrementally.

**Did the agent understand my app correctly?** Yes, the agent understood Stockwise correctly. It captured the target users, the problems the app is meant to solve, its main features and the technical direction.

**What will I add before building?** I will finalise the outstanding founder decisions, set up the project structure, provide my Stockwise design system and configure the required environment variables and external services before starting implementation.