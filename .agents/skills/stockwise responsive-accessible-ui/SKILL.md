
---
name: responsive-accessible-ui
description: Use When creating or changing user-facing screens, layouts, navigation, forms, tables, dialogs, empty/loading/error/success states, responsive behavior, keyboard interaction, focus handling, labels, or accessible feedback. Covers presentation components, page layouts, form UI, navigation, tables, dialogs, and design-system usage across the existing app folders.
---

Load When: Manual. Load when building or modifying user-facing interface components or interaction states.
Skip When: The task is exclusively server-side business logic, database work, authentication/authorization, background processing, or calculations with no UI change.

# Purpose
Help the agent build consistent, usable Stockwise interfaces while respecting the existing design system. The PRD defines the required screens and user experience outcomes; `AGENTS.md` owns the general UI stack and engineering standards.

# Source of truth
Read `docs/PRD.md` §7 for screens, interface states and mobile usability, plus §§8.8–8.9 for accessibility and responsiveness. Follow `AGENTS.md` for Tailwind, the project-owned component system, Lucide React, forms, validation and general implementation standards.

# Instructions
1. Identify the screen, user task and relevant PRD interface states. Inspect the existing design system, tokens, shared components and neighboring screens before building.
2. Reuse existing components and design tokens. Do not create a competing visual language, introduce new UI libraries, or invent tokens when an approved equivalent exists.
3. Build semantic structure with clear headings, labels and control relationships. Use the established form and validation patterns; show field-level errors in a way users can identify.
4. Design for narrow mobile viewports first where the workflow is likely to be used on a phone, then verify tablet and desktop layouts. Do not assume a desktop table or action layout will work on mobile.
5. Keep primary actions reachable and visible. Ensure dialogs, menus, forms, tables and navigation remain usable without clipped content or hidden critical controls.
6. Support keyboard operation, visible focus, meaningful control names and status communication that does not rely on colour alone. Use accessible feedback for important state changes.
7. Implement the appropriate loading, empty, error, success and permission-denied states for the screen. Do not leave users with a blank area or an ambiguous result.
8. Keep presentation separate from business rules. Do not calculate authoritative stock, balances or financial totals in UI components; display values supplied by the appropriate server-side domain logic.
9. Test the affected screen at representative narrow and wide viewports and with keyboard navigation. Use the existing project test tools and add focused interaction tests where appropriate.
10. Compare the result with the PRD's screen requirements and inspect the final diff for visual inconsistencies and unrelated changes.

# Boundaries
- Do not copy the PRD screen inventory, feature behavior or acceptance criteria into this skill.
- Do not duplicate Tailwind, component, icon, form or validation setup from `AGENTS.md`.
- Do not create product behavior, business rules or calculations in the interface.
- Do not own authentication or business-data access controls; load `business-data-security` when those are affected.
- Do not repeat general testing, permissions or Definition of Done instructions from `AGENTS.md`.

# Done checklist
- [ ] Relevant screen requirement and interface states checked.
- [ ] Existing design system and components reused.
- [ ] Mobile, tablet and desktop layouts inspected.
- [ ] Keyboard access and visible focus verified.
- [ ] Labels, errors and status feedback are accessible.
- [ ] Loading, empty, error and success states handled.
- [ ] UI displays authoritative values rather than recalculating them.
- [ ] Focused UI checks/tests completed.
- [ ] Diff and verification gaps reported.

# Example
Task: Build the inventory list. Load this skill, reuse Stockwise's existing table and form patterns, make product search and primary actions usable on a phone, and verify keyboard focus and empty/loading/error states.

# Skill Triggers
- Load `responsive-accessible-ui` manually for screens, layouts, forms, navigation, tables, dialogs, responsive behavior, accessibility, or interface-state work.
