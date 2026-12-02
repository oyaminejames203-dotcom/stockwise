# Stockwise — AGENTS.md

## 1. Project Context

### Project summary
Stockwise is a responsive web application for small product-based businesses in Nigeria. It is built to help owners maintain connected business records through a maintainable, secure, and cost-conscious application.

### Context map
- Read this file before every task.
- Product source of truth: [`docs/PRD.md`](docs/PRD.md). Read relevant sections before planning or changing product behavior.
- `docs/PRD.md` owns product scope, requirements, business rules, calculations, acceptance criteria, open questions, and release gates.
- This file owns coding-agent workflow, engineering standards, and permissions.
- Do not duplicate PRD requirements here. Apply the ownership rule when an apparent conflict can be resolved by document authority. Stop and ask the founder only when a genuine conflict remains, the same document contains incompatible instructions, or resolution requires an unapproved product decision.
- If the PRD or another required context file is missing or unreadable, stop and report that before implementing.

## 2. Technical Environment

### Approved stack and environment
- IDE: Google Antigravity.
- Application: Next.js with TypeScript.
- Data layer: Prisma 7 and PostgreSQL.
- Authentication: Better Auth with email/password and Google sign-in.
- Local database: PostgreSQL 18.7 through Postgres.app.
- Deployment database: Neon PostgreSQL.
- Deployment platform: Vercel.
- Source control: Git and GitHub. Use feature branches for substantial changes.
- Package manager: npm. Do not introduce a second package manager or commit a second lockfile.
- Styling: Tailwind CSS implemented through the founder's Stockwise design system.
- UI: project-owned component system and Lucide React.
- Forms and validation: React Hook Form and Zod.
- Tests: Vitest and Playwright.
- Quality tools: ESLint, Prettier, and TypeScript checks.
- Verified local tools: Node.js 26.13.0, npm 11.20.0, PostgreSQL 18.7, and Git 2.39.5.
- Do not assume any other package version, tool installation, configuration, or script. Inspect the actual environment and lockfile; record exact package versions after project scaffolding.
- Use mutually compatible stable package versions during initial setup. Do not upgrade major versions without founder approval.

### Project structure and commands
- The founder will arrange the project folders manually. Do not create, rename, or impose a folder structure without being asked.
- Inspect the actual repository structure and existing configuration before choosing file locations.
- Treat `package.json`, the lockfile, and checked-in configuration as the authority for existing scripts and commands.
- Do not assume a script exists. If the approved task requires a missing script, explain its purpose and proposed command; add it only when it is part of the approved task. Ask before replacing an existing script, materially changing its behavior, or making unrelated script/configuration changes.
- Use npm for dependency installation and project scripts.
- Use Prisma Migrate for schema changes. Inspect the configured Prisma setup before running migration commands.
- Use `.env.local` for local secrets and deployment-platform environment settings for deployed secrets. Keep `.env.example` placeholders only.

## 3. Engineering Standards

### Implementation and maintainability
- Use TypeScript; avoid `any`. If an exception is necessary, keep it narrow and explain it.
- Keep UI components focused on presentation. Put business rules in server-side application logic, validation at input boundaries, and database operations in the established data-access layer.
- Reuse the existing design system, tokens, and components. Do not introduce a competing visual language or invent design tokens when the design system is available.
- Use consistent naming, small cohesive functions, explicit types, and clear module boundaries.
- Validate all untrusted input on the server with the project's approved validation approach.
- Handle expected failures explicitly; do not silently swallow errors or expose internal stack traces to users.
- Implement responsive and accessible interfaces that satisfy the requirements in `docs/PRD.md` Sections 7.4, 8.8, and 8.9. Use semantic HTML, keyboard access, visible focus, and accessible labels.
- Keep dependencies and infrastructure minimal. Do not expand product scope beyond the approved MVP in `docs/PRD.md` Section 3.

### Security, data integrity, and secrets
- Enforce authentication and business ownership on the server for every operation involving private business data. UI hiding is not authorization.
- Scope every business-data read and write to the authenticated business; add tests for cross-business access denial.
- Keep secrets in environment variables. Never hardcode, expose, print, or commit real credentials, tokens, or private keys.
- Never place server secrets in client-side code or browser-visible responses. Redact sensitive values from logs and errors.
- Keep `.env.example` free of real credentials; use descriptive placeholders only.
- Use database transactions for operations that must succeed or fail together. Make retryable transaction paths safe against duplicate effects.
- Implement transaction correction, reversal, and historical-record behavior according to `docs/PRD.md` Sections 5.7, 6, and 8.2; do not create a competing policy here.
- Follow the security, privacy, financial-integrity, and data-ownership requirements in `docs/PRD.md`.

## 4. Agent Boundaries and Permissions

- Implement only approved scope in `docs/PRD.md`. Do not invent features, product rules, calculations, or acceptance criteria.
- Treat items labelled Proposed, Recommended, Founder decision required, assumptions for validation, and open questions as unapproved.
- Stop before implementing work blocked by an unresolved PRD decision or release gate. Identify the exact decision and ask the founder; do not guess.
- Ask before deleting files or folders, resetting or dropping a database, running destructive migrations, or performing other irreversible operations.
- Ask before changing major architecture, adding major dependencies or external services, changing deployment infrastructure, or altering security-sensitive configuration.
- Never commit, push, publish, or deploy to a remote destination without the founder's explicit permission for that action.
- Do not claim a test, build, deployment, or implementation succeeded unless the relevant operation was actually run and its result inspected.
- Run relevant tests before declaring work done. Also run applicable type checks, lint checks, and build checks when available.
- If a check cannot run, state why and list what remains unverified. Do not describe unverified work as complete.

## 5. Agent Workflow

### For every task
1. Read this file and the relevant sections of `docs/PRD.md`.
2. Inspect the working tree, repository structure, existing implementation, package scripts, and relevant tests before editing.
3. Restate the requested outcome; identify the PRD requirement, affected files, dependencies, risks, and unresolved decisions.
4. Make a small plan. Ask for approval wherever this file or the PRD requires it.
5. Implement one small, independently verifiable piece at a time. Avoid unrelated refactoring and unrelated file changes.
6. Compare the result with the relevant PRD acceptance criteria.
7. Run relevant tests, then applicable type, lint, and build checks. Inspect failures, fix them, and repeat the checks.
8. Review the final diff for regressions, unintended changes, secrets, and unrelated edits.
9. Report the outcome before ending the task.

### Definition of Done
A task is done only when:
- The requested change matches the relevant approved PRD requirement.
- Relevant acceptance criteria are satisfied.
- Relevant tests and applicable quality checks have been run and passed.
- The final changes have been inspected.
- No unresolved blocker is being represented as complete.

If any condition is not met, report the task as incomplete and identify the remaining work.

### Completion report and handoff
For each task, report:
- What changed and why.
- Files created or modified.
- Commands and checks actually run, with pass/fail results.
- Known limitations, blockers, and unresolved founder decisions.
- Current project progress and the next logical step.

At the start of a later task, reread the relevant context rather than relying on assumptions from a previous session. If this file needs updating, explain the proposed change and obtain the founder's approval before editing it.

# Skill Triggers

Use these triggers to load the matching Antigravity skill. Skills provide focused implementation guidance; `docs/PRD.md` remains the product source of truth and `AGENTS.md` remains the source of engineering workflow, stack, standards and permissions.

- **Automatic — `business-data-security`:** Load before inspecting or changing authentication, sessions, authorization, private business-data reads/writes, server actions/routes, private exports, or security-sensitive configuration.
- **Manual — `inventory-stock-lifecycle`:** Load for products, inventory, stock quantities/states, reservations, stock movements, adjustments, units, conversions, or low-stock behavior. Also load it when a purchase, sale, order, production entry, return or import changes stock.
- **Manual — `transaction-lifecycle`:** Load for purchase, sale, order, payment, production, expense, return, refund, cancellation, reversal, or transaction-history work.
- **Manual — `costing-financial-reporting`:** Load for inventory valuation, costing, COGS, financial balances, monetary calculations, dashboard metrics, or report work. Also load it when a transaction or stock change affects these areas.
- **Manual — `csv-data-import-export`:** Load for CSV templates, uploads, parsing, validation, imports, exports, batch processing, or file-transfer retries.
- **Manual — `responsive-accessible-ui`:** Load for screens, layouts, forms, navigation, tables, dialogs, responsive behavior, accessibility, or interface-state work.

If a task crosses domains, load each relevant skill. For example, a sale that changes stock and customer balances may require `transaction-lifecycle`, `inventory-stock-lifecycle`, and `costing-financial-reporting`; a screen for that workflow may also require `responsive-accessible-ui`. Do not copy requirements between skills; follow their ownership boundaries and refer to the relevant PRD sections.
