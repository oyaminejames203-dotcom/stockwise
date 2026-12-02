# Stockwise --- AGENTS.md Discovery Questions, Answers and Reasons

This document records the questions asked while preparing Stockwise's
`AGENTS.md`, the answers I gave, and why I made each decision.

The reasons explain the thinking behind the decisions. Where a reason
was not explicitly stated during discovery, it is written as the
practical reason for the decision rather than presented as a direct
quote from me.

------------------------------------------------------------------------

## 1. Current project state

**Question**

Where is Stockwise right now?

-   A. I haven't scaffolded the project yet.
-   B. I've created the project, but haven't started implementing
    features.
-   C. I've started implementing features.
-   D. I have an existing codebase I want the agent to continue working
    on.

**My answer**

> Ideation stage with known features. The project does not exist yet.

**Why I chose this answer**

I am still planning Stockwise and have not started building the
application. I already have an idea of the features I want, but there is
no existing project or codebase for Antigravity to work with. This is
important because the agent should not assume that files, folders,
dependencies or project configurations already exist.

## 2. Development environment and versions

**Question**

What versions of Node.js, npm, pnpm, Git and PostgreSQL are installed on
my laptop?

The requested terminal commands were:

``` bash
node -v
pnpm -v
npm -v
git --version
psql --version
```

**My answer --- confirmed terminal output**

  Tool                      My installed version
  ------------------------- ------------------------
  Operating system          macOS
  Node.js                   26.13.0
  npm                       11.20.0
  pnpm                      12.18.0
  Git                       2.39.5 (Apple Git-154)
  PostgreSQL                18.7
  PostgreSQL installation   Postgres.app

**Why I provided these answers**

I checked the versions so that the project instructions would reflect
the tools already installed on my laptop. This helps avoid unnecessary
installations and makes it easier to identify compatibility issues when
setting up Stockwise.

It also gives Antigravity a clear picture of my development environment
instead of making it guess which versions are available.

**Note:** These are the versions installed on my laptop. They are not
the versions of project dependencies, because Stockwise has not been
scaffolded yet.

## 3. Frontend and UI tools

**Question**

Do I approve the recommended frontend tools?

  Decision        Recommendation
  --------------- -----------------------------------
  Styling         Tailwind CSS
  UI components   Custom Stockwise component system
  Icons           Lucide React
  Forms           React Hook Form
  Validation      Zod

**My answer**

> I approve all five, but with my design system as an addition to the
> recommended styling.

**Final answer**

-   Tailwind CSS.
-   My own Stockwise design system.
-   A custom Stockwise component system.
-   Lucide React.
-   React Hook Form.
-   Zod.

**Why I chose this answer**

I chose these tools because they provide a good starting point for
building and maintaining Stockwise's interface.

Tailwind CSS will help with styling, while my own design system will
make sure the application has a consistent look and feel. I don't want
the interface to depend on an unrelated design system that does not
match the direction I have in mind for Stockwise.

A custom component system will also help me reuse interface elements
across different screens. Lucide React will provide icons, React Hook
Form will help manage forms, and Zod will help validate user input.

## 4. Authentication and backend

### 4a. Authentication and backend recommendation

**Question**

Do I already have an authentication provider in mind, or would I like
practical options compared and a recommendation?

**My answer**

> Recommend Authentication and backend.

**Why I chose this answer**

I wanted a recommendation because I had not made a final choice about
the authentication provider or backend setup. I would rather understand
the available options and choose an approach that works well with
Stockwise's technology stack than select a tool without knowing whether
it is suitable.

### 4b. Database hosting

**Question**

Where should the database run during development?

-   A. Locally through Postgres.app during development, with a managed
    database for deployment.
-   B. Managed PostgreSQL from the beginning.
-   C. Another arrangement.

**My answer**

> A.  

**Why I chose this answer**

I already have PostgreSQL installed locally through Postgres.app, so
using it during development means I can work on Stockwise without
depending on an internet connection or paying for a hosted database
while building locally.

For deployment, I can move to a managed PostgreSQL service so the live
application has a database hosted for production use.

**Final answer**

-   Local development: PostgreSQL through Postgres.app.
-   Deployment: Managed PostgreSQL through Neon.

## 5. Testing and code quality

**Question**

Do I approve the recommended testing and code-quality tools?

  Purpose                        Recommendation
  ------------------------------ ---------------------
  Unit and integration tests     Vitest
  Browser and end-to-end tests   Playwright
  Linting                        ESLint
  Formatting                     Prettier
  Type checking                  TypeScript compiler

**My answer**

> Yes.

**Why I chose this answer**

I approved these tools because I want Stockwise to be tested properly as
it is being developed, rather than waiting until the application is
almost finished to discover problems.

Vitest will help test individual functions and business logic.
Playwright will help test complete user journeys in the browser. ESLint
and Prettier will help maintain code quality and consistency, while
TypeScript checks will help identify type-related errors.

Testing is especially important for Stockwise because mistakes in stock
quantities, sales, expenses or financial calculations could affect a
business owner's records and decisions.

The tests should therefore pay particular attention to business-data
isolation, stock movements, financial calculations, transaction failures
and safe retries---not only whether pages render.

## 6. Git, deployment and environment management

### 6a. GitHub

**Question**

Am I using GitHub for Stockwise?

**My answer**

> Yes.

**Why I chose this answer**

I want to use GitHub to keep Stockwise's source code in a remote
repository. This gives me a place to manage the project's code history
and keep track of changes as development progresses.

### 6b. Branching

**Question**

Do I prefer working directly on `main`, or using feature branches?

**My answer**

> Feature branches for substantial changes.

**Why I chose this answer**

I chose feature branches so that substantial changes can be worked on
separately from the main branch. This makes it easier to review and test
changes before they become part of the main codebase.

It also reduces the risk of unfinished work affecting the main version
of Stockwise.

### 6c. Deployment

**Question**

Is Vercel my preferred hosting platform?

**My answer**

> Yes.

**Why I chose this answer**

I chose Vercel because Stockwise is being built with Next.js, and Vercel
supports deploying Next.js applications. It gives me a straightforward
way to publish the application when it is ready.

### 6d. Secrets and environment variables

**Question**

Am I comfortable keeping local credentials in `.env.local`, with
production secrets configured in the hosting platform?

**My answer**

> Yes.

**Why I chose this answer**

I want to keep private information such as database credentials and API
keys out of the application code. Using `.env.local` for local
development and the hosting platform's environment settings for
production helps keep those values separate from the code that is stored
in GitHub.

### 6e. Database migrations

**Question**

Am I comfortable with Prisma Migrate for schema changes?

**My answer**

> Yes.

**Why I chose this answer**

I chose Prisma Migrate because Stockwise uses Prisma as its ORM. It will
help manage changes to the database structure as the application
develops and make those changes easier to track.

**Final answers**

-   GitHub for source control.
-   Feature branches for substantial changes.
-   Vercel for deployment.
-   `.env.local` for local secrets.
-   Production secrets configured in the hosting platform.
-   Prisma Migrate for database schema changes.
-   No remote push without my explicit permission.

## 7. Folder structure and architecture

**Question**

Should the agent inspect an existing project structure or recommend one
for a new project?

**My answer**

> The project doesn't exist yet.

**Further clarification**

> Only the `AGENTS.md` would be at the root. I will arrange the folder
> structure manually.

I also confirmed the PRD location:

> `docs/PRD.md`

**Why I chose this answer**

Since Stockwise has not been scaffolded, there is no existing folder
structure for Antigravity to inspect or continue using.

I want to arrange the project folders myself so I can understand and
control how the project is organised. Antigravity should not create,
move or reorganise folders without being asked.

Keeping `AGENTS.md` at the root makes the agent instructions easy to
find, while placing the PRD in `docs/PRD.md` keeps the product
requirements in the documentation folder.

**Final answers**

-   I will arrange the project folders manually.
-   `AGENTS.md` will be at the project root.
-   The PRD will be at `docs/PRD.md`.
-   The agent must not impose or reorganise the folder structure without
    my approval.

## 8. Approval of authentication and backend recommendations

**Question**

Do I approve these technical recommendations?

-   Authentication: Better Auth with email/password and Google sign-in.
-   ORM version: Prisma 7 for compatibility with Better Auth's Prisma
    adapter.
-   Managed PostgreSQL: Neon.
-   Backend: Next.js App Router with server-side business logic; no
    separate backend service.
-   Package manager: npm.

**My answer at the time**

> Yes.

**Why I approved the recommendations**

I approved Better Auth because Stockwise needs user authentication,
including email/password and Google sign-in. I wanted an authentication
solution that could work with the rest of the selected stack.

I approved Prisma 7 because it was recommended for compatibility with
the Better Auth Prisma adapter.

I approved Neon because I needed a managed PostgreSQL database for
deployment, while keeping Postgres.app for local development.

I approved the Next.js App Router with server-side business logic
because it allows the initial application to use Next.js for both the
frontend and server-side operations, without introducing a separate
backend service at the beginning.

**Package manager clarification**

The original answer in this discovery record was npm. However, after
reviewing the technical decisions again, I explicitly confirmed **pnpm**
as the package manager for Stockwise.

Therefore, the current final decision is:

-   Package manager: pnpm.
-   Do not use npm or Yarn lockfiles for the project.
-   Use pnpm for dependency installation, scripts and lockfile
    management.

The earlier npm answer is retained here as part of the discovery
history, but it is superseded by my later confirmation of pnpm.

## 9. Development environment confirmation

**Question**

Can I confirm the installed versions of Node.js, npm, pnpm, Git and
PostgreSQL?

**My answer**

  Command            Confirmed result
  ------------------ -----------------------------------------
  `node -v`          `v26.13.0`
  `npm -v`           `11.20.0`
  `pnpm -v`          `12.18.0`
  `git --version`    `git version 2.39.5 (Apple Git-154)`
  `psql --version`   `psql (PostgreSQL) 18.7 (Postgres.app)`

**Why I confirmed these answers**

I reran the commands to make sure the versions were correct and to avoid
recording incorrect information in `AGENTS.md`.

The PostgreSQL command had an error the first time because it was
entered twice on the same line. I ran it again correctly and confirmed
that PostgreSQL 18.7 was installed through Postgres.app.

This gives the project instructions an accurate record of my local
development environment.

# Final consolidated technical decisions

The table below reflects the final decisions, including later
clarifications.

  -----------------------------------------------------------------------
  Area                    Final answer            Why
  ----------------------- ----------------------- -----------------------
  Project stage           Ideation; features are  The application has not
                          known                   been scaffolded, so the
                                                  agent must not assume
                                                  an existing codebase.

  Existing codebase       None                    There are no existing
                                                  project files or
                                                  configurations to
                                                  continue from.

  IDE                     Google Antigravity      This is the development
                                                  environment I will use
                                                  to build Stockwise.

  Node.js                 Installed version:      This records the
                          26.13.0                 version available in my
                                                  local environment.
                                                  Compatibility must be
                                                  checked when
                                                  scaffolding.

  Package manager         pnpm                    I explicitly selected
                                                  pnpm for consistent
                                                  dependency and lockfile
                                                  management.

  Framework               Next.js                 It is the selected
                                                  framework for the web
                                                  application.

  Language                TypeScript              It provides type
                                                  checking and helps
                                                  catch errors during
                                                  development.

  TypeScript strict mode  Enabled                 It helps identify
                          (`strict: true`)        potential type errors
                                                  and encourages more
                                                  reliable code.

  ORM                     Prisma 7                It manages database
                                                  access and is the
                                                  selected version for
                                                  the Better Auth Prisma
                                                  adapter compatibility.

  Database                PostgreSQL              It is the selected
                                                  relational database for
                                                  Stockwise.

  Local database          PostgreSQL 18.7 through It allows local
                          Postgres.app            development without
                                                  depending on a hosted
                                                  database.

  Managed database        Neon                    It provides managed
                                                  PostgreSQL for
                                                  deployment.

  Authentication          Better Auth             It provides the
                                                  authentication solution
                                                  for Stockwise.

  Authentication methods  Email/password and      These are the selected
                          Google sign-in          sign-in methods.

  Backend architecture    Next.js App Router with It avoids introducing a
                          server-side business    separate backend
                          logic                   service for the initial
                                                  architecture.

  Styling                 Tailwind CSS + my own   Tailwind supports
                          Stockwise design system implementation while my
                                                  design system controls
                                                  the product's visual
                                                  consistency.

  UI components           Custom Stockwise        Reusable components
                          component system        help keep the interface
                                                  consistent.

  Icons                   Lucide React            Provides the icon set
                                                  for the interface.

  Forms                   React Hook Form         Helps manage form state
                                                  and submissions.

  Validation              Zod                     Provides structured
                                                  input validation.

  Unit/integration        Vitest                  Tests individual
  testing                                         functions and
                                                  application logic.

  End-to-end testing      Playwright              Tests complete user
                                                  journeys in the
                                                  browser.

  Linting                 ESLint                  Helps identify
                                                  code-quality issues.

  Formatting              Prettier                Keeps code formatting
                                                  consistent.

  Type checking           TypeScript compiler     Checks types during
                                                  development.

  Source control          GitHub                  Stores and tracks the
                                                  project's source code.

  Branching               Feature branches for    Keeps substantial work
                          substantial changes     separate from `main`
                                                  while it is being
                                                  developed and reviewed.

  Deployment              Vercel                  Hosts the Next.js
                                                  application.

  Local secrets           `.env.local`            Keeps local credentials
                                                  outside the application
                                                  source code.

  Production secrets      Hosting-platform        Keeps production
                          environment settings    credentials separate
                                                  from local development.

  Database migrations     Prisma Migrate          Tracks and manages
                                                  database schema
                                                  changes.

  Project structure       I will arrange folders  I want to control the
                          manually                organisation of the
                                                  project.

  Agent instruction file  `AGENTS.md` at the      Makes the development
                          project root            instructions accessible
                                                  to the coding agent.

  Product requirements    `docs/PRD.md`           Keeps product
  document                                        requirements in the
                                                  documentation folder.
  -----------------------------------------------------------------------

## Important implementation notes

1.  Stockwise has not been scaffolded yet. There is no `package.json`,
    lockfile, project script or installed project dependency version to
    report.
2.  The versions listed for Node.js, npm, pnpm, Git and PostgreSQL are
    the versions installed on my laptop.
3.  Project dependency versions must be checked for compatibility and
    recorded during scaffolding.
4.  Use stable, mutually compatible versions when setting up the
    project. Do not invent versions or claim that dependencies have
    already been installed.
5.  Use pnpm for project dependency installation, scripts and lockfile
    management.
6.  My Stockwise design system must guide the UI implementation.
7.  I control the project folder arrangement. Do not create or
    reorganise folders without my instruction.
8.  `docs/PRD.md` remains the source of truth for product requirements
    and unresolved product decisions.

## Final reliability check

-   Every recorded answer is included.
-   Each answer has a reason explaining the decision.
-   Historical answers are distinguished from later clarifications.
-   The final package manager is pnpm, reflecting my latest explicit
    decision.
-   Installed environment versions are not confused with project
    dependency versions.
-   No project setup or implementation is claimed to have happened when
    Stockwise has not yet been scaffolded.
