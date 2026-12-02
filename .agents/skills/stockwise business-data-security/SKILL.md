
---
name: business-data-security
description: Use When implementing or changing authentication, account sessions, password recovery, business ownership, business-scoped data access, protected server actions or routes, private customer/supplier/business records, privacy controls, account-data access, or security-sensitive data handling. Covers auth, session, authorization, server route/action, and business-data access code across the existing app folders.
---

Load When: Automatic for authentication, session, authorization, private business-data access, server actions/routes, or security-sensitive data handling. Load this skill before inspecting or changing those paths.
Skip When: The task is purely visual and does not expose, fetch, mutate, or protect private data; or is unrelated to account, session, authorization, or data access.

# Purpose
Provide a security-focused review method for Stockwise's owner-only business data model. The PRD defines the required product outcomes; `AGENTS.md` defines baseline security practices and permissions.

# Source of truth
Read relevant parts of `docs/PRD.md` §§2.1, 4 A, 4 B, 8.4–8.5 and EC-032–EC-033 in §11. Check account-deletion and session-related decisions in §§12–13 before implementing affected behavior. Follow `AGENTS.md` security and agent-boundary instructions.

# Instructions
1. Identify the protected resource, the authenticated principal, the owning business and every entry point that can read or change the resource.
2. Inspect the current authentication/session integration and existing authorization/data-access patterns. Do not assume a library configuration or security control exists without verifying it.
3. Enforce authorization on the server for every protected operation. Treat client-side route guards, hidden buttons and submitted business IDs as untrusted.
4. Derive the permitted business scope from the authenticated server-side identity and established ownership relationship. Do not trust a business identifier supplied by the browser as proof of access.
5. Apply the same ownership boundary to list, detail, search, filter, count, export, update, delete, background and nested-record operations. Check linked records as well as top-level records.
6. Validate input and reject unauthorised or malformed requests without leaking whether another business's private records exist. Return safe user-facing errors and keep sensitive details out of logs.
7. Review session creation, expiry, logout, password reset and account-linking behavior against the approved PRD policy. Stop if an implementation depends on an unapproved session or deletion decision.
8. Add tests proving an owner can access their own permitted data and cannot access another business's data through direct IDs, list filters, nested relationships or mutation paths.
9. Check that secrets remain server-side and use only the approved environment/configuration approach in `AGENTS.md`.
10. Review the final diff for bypasses, accidental data exposure and unrelated changes. Report test evidence and anything not verified.

# Boundaries
- Do not copy PRD authentication, privacy or security requirements into this skill.
- Do not define new roles, staff access, multi-business access or retention policy.
- Do not replace or duplicate Better Auth configuration instructions in `AGENTS.md`.
- Do not repeat `AGENTS.md` secret-handling, permission, stack or general Definition of Done rules.
- Do not assume a security control is implemented merely because the PRD requires it.

# Done checklist
- [ ] Protected resources and all access paths identified.
- [ ] Authorization is enforced server-side.
- [ ] Business scope comes from trusted authenticated context.
- [ ] Reads, writes, nested records and exports are business-scoped.
- [ ] Errors and logs do not expose private data or secrets.
- [ ] Pending account/session policy was not guessed.
- [ ] Cross-business denial tests cover relevant paths.
- [ ] Existing checks and final diff were inspected.
- [ ] Verification gaps are explicitly reported.

# Example
Task: Add a customer detail page. Load this skill automatically, scope the server query to the authenticated owner's business, and test that changing the customer ID in the URL cannot reveal another business's customer.

# Skill Triggers
- Load `business-data-security` automatically for authentication, sessions, authorization, private business-data reads/writes, server actions/routes, exports of private data, or security-sensitive configuration.
