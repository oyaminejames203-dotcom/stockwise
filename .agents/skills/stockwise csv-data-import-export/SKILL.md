
---
name: csv-data-import-export
description: Use When implementing or changing CSV templates, inventory CSV upload, row parsing, field validation, duplicate matching, import previews, import confirmation, batch writes, export generation, filtered exports, or interrupted import/export retry behavior. Covers CSV and file-transfer code in the existing inventory, import, export, and data-transfer folders.
---

Load When: Manual. Load for CSV template, upload, validation, import, export, batch processing, or retry work.
Skip When: The task only changes product or stock business rules, transaction calculations, authentication, or ordinary forms that do not process CSV files.

# Purpose
Guide safe movement of Stockwise records through CSV files. The PRD owns the supported fields, import outcomes and export scope; this skill covers implementation approach and verification.

# Source of truth
Read `docs/PRD.md` §§4 C11 and L1, EC-040 and EC-046 in §11, OQ-020 and OQ-023 in §12, and Gate F in §13. Confirm the current decision status before implementing. Follow `AGENTS.md` for server validation, permissions, dependencies and testing.

# Instructions
1. Confirm whether the requested import/export behavior is approved for the target release. Stop if the task depends on an unresolved import policy or export pilot decision.
2. Inspect the existing data model, product validation path, business ownership checks and file-handling utilities. Reuse established domain validation instead of creating a second set of product rules.
3. Treat uploaded files and every cell as untrusted input. Enforce file type/size limits only when they are already approved or configured. Do not invent limits; if a limit is required but not defined, ask before choosing one. Parse defensively and reject malformed structures safely.
4. Produce row- and field-specific validation results that can be reviewed before any write. Do not silently discard invalid rows or silently change user-provided values.
5. Apply duplicate matching only according to the approved PRD policy. Do not invent matching keys or merge records based on a guess.
6. Make import writes safe and consistent with the approved all-or-nothing or valid-rows-only outcome. Use a stable import ID or another approved duplicate-prevention method so retries cannot create duplicate records.
7. Scope all imported and exported records to the authenticated business. Load `business-data-security` when access-control behavior is part of the task.
8. For exports, apply the approved record eligibility and filters consistently. Exclude other businesses' data and avoid exposing internal fields or secrets.
9. Do not mark an interrupted, partial or failed export as successful. Make completion and failure status explicit and permit only safe retries.
10. Test valid, invalid, duplicate, empty, interrupted and repeated-file cases as applicable. Test the configured upload-size boundary only when one exists. Verify imported rows and exported totals against source records.
11. Report the decision status, actual test results and any unsupported or unverified cases.

# Boundaries
- Do not copy the PRD's CSV requirements, row policy, field list or acceptance criteria.
- Do not decide import partial-success behavior, duplicate matching or export pilot inclusion.
- Do not own product/stock rules; reuse the owning domain implementation and `inventory-stock-lifecycle`.
- Do not implement a separate authorization system; use `business-data-security`.
- Do not repeat general validation, permission, dependency or testing rules from `AGENTS.md`.

# Done checklist
- [ ] Relevant PRD decision and Gate F checked.
- [ ] Input is parsed and validated defensively.
- [ ] Row/field errors are reviewable before writes.
- [ ] Duplicate policy matches the approved decision.
- [ ] Import writes and retries cannot duplicate effects.
- [ ] Export is business-scoped and filter-correct.
- [ ] Failed or incomplete work is not reported as successful.
- [ ] Focused import/export tests pass.
- [ ] Limitations and verification results are reported.

# Example
Task: Build the inventory CSV import preview. Load this skill, verify the import policy is approved, parse the file, show row-level errors and duplicate warnings, and ensure no product is written before the user confirms.

# Skill Triggers
- Load `csv-data-import-export` manually for CSV templates, uploads, parsing, validation, imports, exports, batch processing, or file-transfer retries.
