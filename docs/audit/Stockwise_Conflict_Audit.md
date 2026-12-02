# Stockwise Conflict Audit

Stockwise documentation audit
I reviewed the attached audit instructions, the complete 112-line AGENTS.md, and the complete 2,169-line PRD.md.

Overall assessment: The two documents are already substantially aligned. The PRD clearly establishes itself as the authority for product requirements, business rules and acceptance criteria. AGENTS.md generally stays focused on engineering practices, permissions and workflow.

The main problem is not a fundamental disagreement between the files. It is a handful of duplicated rules, one overly restrictive agent instruction, and several gaps or inconsistencies inside the PRD's own release gates and product definitions.

I would preserve most of both documents rather than rewrite them from scratch. The harmonisation should be targeted: retain the PRD's product detail, make AGENTS.md more precise, and ensure every unresolved decision has a corresponding implementation gate.
## 1. Audit summary

| Area | Assessment |
|---|---|
| Product authority | Clear — PRD owns product scope and rules |
| Agent authority | Clear — AGENTS.md owns engineering behaviour |
| Cross-document conflicts | No major direct conflict found |
| Duplication | Some unnecessary repetition |
| PRD internal consistency | Needs corrections |
| Release-gate coverage | Some open decisions lack gates |
| Agent workflow | One instruction may block normal work |

The current documents are a good foundation, but I would not yet call them fully harmonised or ready to serve as an unambiguous implementation authority.

## 2. Document ownership table
This table groups related requirements while covering the meaningful topics in both documents.
| Topic | PRD location | AGENTS.md location | Correct owner | Assessment / action |
| --- | --- | --- | --- | --- |
| Product purpose, vision, positioning | §1.1–1.3 | §1 | PRD | Keep product detail in PRD; retain only a short project summary in AGENTS.md |
| Target users and business categories | §1.4, §2 | §1 | PRD | Correctly owned; AGENTS summary is sufficient |
| Product principles and goals | §1.5–1.6 | — | PRD | Correct |
| Success metrics and pilot targets | §1.7 | — | PRD | Correct; preserve proposed status |
| User needs, archetypes and journeys | §2 | — | PRD | Correct |
| MVP scope and exclusions | §3 | §3.1, §4 | PRD | Remove the repeated AI exclusion from AGENTS.md; point to PRD scope |
| Functional requirements and features | §4 | §4–5 | PRD | AGENTS.md should reference, not reproduce, requirements |
| Business rules | §5 | §3.2, §4 | PRD | Remove the repeated historical-record rule from AGENTS.md |
| Financial definitions and formulas | §6 | §3.2, §4 | PRD | Keep canonical definitions in PRD |
| Screen inventory and UI states | §7 | §3.1 | PRD | AGENTS.md may retain implementation standards, with a PRD reference |
| Non-functional product requirements | §8 | §3 | PRD | Keep product outcomes in PRD; engineering methods in AGENTS.md |
| Security and privacy requirements | §8.4–8.5 | §3.2, §4 | PRD for required outcomes; AGENTS.md for implementation behaviour | Keep both at their respective levels; avoid repeating the same rule verbatim |
| Backup and recovery requirements | §8.6, §12–13 | — | PRD | Correct ownership; align pilot and public-launch timing |
| Technical stack and environment | §9 reference | §2 | AGENTS.md | Correct |
| Folder and project-structure boundaries | — | §2 | AGENTS.md | Correct |
| Engineering standards and coding practices | — | §3 | AGENTS.md | Correct |
| Validation, error handling and accessibility implementation | §8, §7 | §3 | PRD for outcomes; AGENTS.md for implementation | Keep both, but make the cross-reference explicit |
| Database transactions and safe retries | §8.2–8.3 | §3.2 | PRD for expected integrity; AGENTS.md for implementation | Correctly complementary |
| Secrets and environment variables | §8.4–8.5 | §2.37–44, §3.2, §4 | AGENTS.md | Consolidate repeated secret-handling instructions within AGENTS.md |
| Agent permissions and approval boundaries | §12–13 for product gates | §4 | AGENTS.md | Correct |
| Unresolved decisions and release gates | §12–13 | §1, §4–5 | PRD owns decisions; AGENTS.md owns agent response | Correct in principle; improve gate coverage |
| Implementation workflow | — | §5 | AGENTS.md | Correct |
| Testing and verification | §4 acceptance criteria, §8, §11 | §3, §5 | PRD for acceptance; AGENTS.md for verification process | Correct |
| Definition of Done | §4, §14 | §5 | PRD for feature acceptance; AGENTS.md for task completion | Correct; retain both distinct meanings |
| Completion report and handoff | — | §5 | AGENTS.md | Correct |
| Document control and change authority | §15 | §1, §5 | Each document owns its own control; PRD owns product change authority | Keep concise and consistent |

## 3. Detailed issue register
Risk is ranked by the potential impact on implementation, data integrity and agent behaviour.
### High-priority issues
### ISS-01 — CSV import has an open decision but no corresponding release gate
- Category: Gap.
- Risk: High.
- Location: PRD.md, §3.1, lines 390–391; §4 C11, lines 674–689; §12 OQ-020, lines 2033–2036.
- Exact quotation: “CSV inventory import, after import behavior is approved.”
- Exact quotation: “Founder/product decision required: Approve whether valid rows may be imported when other rows fail.”
- Problem: OQ-020 explicitly blocks CSV import, but none of the release gates names CSV import or its partial-import decision.
- Risk to the project: An agent could reach the CSV import feature and treat the functional description as sufficient, even though the import policy remains unapproved.
- Recommended fix: Add CSV import policy approval to a dedicated import release gate, or add it explicitly to an existing gate.
- Ownership: PRD.
- Action: Add a release-gate reference.
### ISS-02 — Backup timing is inconsistent between the non-functional requirements and release gates
- Category: Ambiguity / internal inconsistency.
- Risk: High.
- Location: PRD.md, §8.6, lines 1602–1613; §13 Gate D, lines 2080–2087; Gate E, lines 2089–2096.
- Exact quotation: “Before public launch: A documented database backup process must exist.”
- Exact quotation: “Test backup and restoration.”
- Problem: The backup section introduces its requirements as public-launch requirements, while Gate D requires backup and restoration testing before the pilot.
- Risk to the project: The team may interpret backup testing as optional until public launch, or may be unsure which backup requirements block the pilot.
- Recommended fix: Define a minimum backup and restore test required before the pilot, then retain the complete operational backup, retention and recovery targets as public-launch requirements.
- Ownership: PRD.
- Action: Clarify and align the two gates.
### ISS-03 — Physical stock and damaged/unavailable stock are not sufficiently distinguished
- Category: Ambiguity / product-definition gap.
- Risk: High.
- Location: PRD.md, §4 C8, lines 631–651; §4 I1, lines 962–975; §12 OQ-015 and OQ-016, lines 2007–2015.
- Exact quotation: “Physical on-hand: Total units physically held, including reserved and damaged/unavailable units.”
- Exact quotation: “Adjustment identifies whether physical, damaged/unavailable or another approved stock state changes.”
- Problem: The document groups damaged and unavailable stock together, but also refers to missing stock and stock-count corrections. Damaged goods may still be physically held; missing goods are not.
- Risk to the project: Stock totals and inventory valuation may become inconsistent if physically held damaged goods and missing/lost goods are represented as the same state.
- Recommended fix: Keep the current model marked as pending, but explicitly require the founder to distinguish physically held damaged stock from missing/lost stock before finalising the state model and adjustment rules.
- Ownership: PRD.
- Action: Clarify the unresolved product decision; do not invent the final model.
### ISS-04 — Purchase-cost decisions are not fully represented in the release gates
- Category: Gap.
- Risk: High.
- Location: PRD.md, §4 D3, lines 717–733; §12 OQ-018 and OQ-019, lines 2022–2031; §13 Gate A, lines 2057–2063.
- Exact quotation: “Confirm which purchase costs are included in the inventory cost basis and approve rounding.”
- Exact quotation: “Decide whether transport and other direct purchase costs enter inventory cost.”
- Problem: The PRD identifies purchase-cost and unassigned-payable decisions, but Gate A does not explicitly require their approval before purchasing implementation.
- Risk to the project: The agent could implement purchase costing or supplier balances using an unapproved assumption.
- Recommended fix: Add purchase-cost basis, ancillary costs and unassigned-payable treatment to the purchasing implementation gate.
- Ownership: PRD.
- Action: Add explicit gate references.
### ISS-05 — AGENTS.md instructs the agent to stop for missing scripts, even when adding a normal project script may be part of the task
- Category: Overly restrictive agent instruction.
- Risk: High.
- Location: AGENTS.md, §2, line 41.
- Exact quotation: “If a required script is missing, explain the gap and ask before adding or changing scripts.”
- Problem: This can block ordinary project setup or implementation when a needed script does not yet exist. It does not distinguish between adding a necessary project script and changing an existing script's behaviour.
- Risk to the project: The coding agent may repeatedly ask for approval for routine setup work, even when the requested task already includes scaffolding or implementation.
- Recommended fix: Require the agent to inspect existing scripts first. It may propose and add a necessary script when it is within the approved task scope, while seeking approval before replacing existing scripts, changing their behaviour materially, or performing unrelated configuration changes.
- Ownership: AGENTS.md.
- Action: Rewrite.
### Medium-priority issues
### ISS-06 — AI exclusion is duplicated in AGENTS.md
- Category: Duplication / misplaced product-scope rule.
- Risk: Medium.
- Location: PRD.md, §3.2–3.3, lines 400–421; AGENTS.md, §3, line 56.
- Exact quotation: “Do not add AI features or services to the MVP.”
- Problem: The PRD owns MVP scope and already states that AI is excluded. AGENTS.md repeats the product decision.
- Risk to the project: A future scope change could update one document but not the other.
- Recommended fix: Replace the repeated exclusion with a general instruction to follow the approved scope in the PRD.
- Ownership: PRD.
- Action: Remove duplicate and reference the PRD.
### ISS-07 — Historical financial and stock record rules are repeated in AGENTS.md
- Category: Duplication / misplaced business rule.
- Risk: Medium.
- Location: PRD.md, §5.7 BR-042–043, lines 1315–1318; AGENTS.md, §3.2, line 65.
- Exact quotation: “Preserve traceability of completed financial and stock records. Do not silently rewrite historical records.”
- Problem: The PRD already owns the canonical correction and reversal rules.
- Risk to the project: A future change to correction policy could leave a second version in AGENTS.md.
- Recommended fix: Replace the repeated rule with a reference to the relevant PRD business rules. AGENTS.md can still describe the engineering safeguards used to implement them.
- Ownership: PRD.
- Action: Replace with reference.
### ISS-08 — The document conflict rule is too broad
- Category: Ambiguity.
- Risk: Medium.
- Location: AGENTS.md, §1, line 13.
- Exact quotation: “If documents genuinely conflict, stop and ask the founder to resolve the conflict.”
- Problem: The ownership rule already resolves many apparent conflicts: the PRD decides product behaviour, while AGENTS.md decides agent behaviour. The current wording could make the agent stop even when the authority boundary resolves the issue.
- Risk to the project: Unnecessary interruptions and repeated clarification requests.
- Recommended fix: Instruct the agent to apply the ownership rule first. Stop and ask only when the conflict remains unresolved, occurs within the same authority, or requires a founder decision.
- Ownership: AGENTS.md.
- Action: Rewrite.
### ISS-09 — Backup requirements mix product outcomes with operational implementation decisions
- Category: Ownership ambiguity.
- Risk: Medium.
- Location: PRD.md, §8.6, lines 1602–1613.
- Exact quotation: “Approve backup frequency, recovery time objective and recovery point objective.”
- Problem: These are operational reliability requirements, but the PRD is still the right place to define the product's required recovery outcomes. The phrase “Founder/engineering decision required” does not clearly distinguish product acceptance from technical implementation.
- Risk to the project: The founder may be asked to decide technical implementation details rather than approve the required recovery expectations.
- Recommended fix: Keep recovery expectations and release requirements in the PRD. Let AGENTS.md govern how the agent proposes and implements the approved backup approach, with approval required for infrastructure changes.
- Ownership: PRD for requirements; AGENTS.md for implementation and permissions.
- Action: Clarify the decision boundary.
### ISS-10 — CSV export is described as a feature but its pilot scope is not explicit
- Category: Scope ambiguity.
- Risk: Medium.
- Location: PRD.md, §1.5, §2.4, §2.5 Journey G, §3.1, and §4 L1.
- Exact quotation: “Users can export eligible records.”
- Exact quotation: “Users can export eligible records. Filters are respected.”
- Problem: CSV export appears in user needs, journeys and functional requirements, but it is not explicitly listed in the closed-pilot core scope. PDF export is explicitly deferred, but CSV export's pilot status is not.
- Risk to the project: The coding agent may include or exclude CSV export based on inference.
- Recommended fix: Make CSV export's pilot status explicit in §3.1 or mark it as deferred. Do not infer the decision from the existence of L1.
- Ownership: PRD.
- Action: Clarify scope. This remains a founder decision if the existing wording does not establish the intended pilot commitment.
### ISS-11 — Some functional requirements lack explicit “Done when” criteria
- Category: Acceptance-criteria gap.
- Risk: Medium.
- Location: PRD.md, §4 D3, K2, K3, L2 and L3.
- Exact quotation: D3 defines the weighted-average formula and required treatment but does not provide a complete Done when statement.
- Problem: The PRD's reliability checklist says major features have Done When criteria, but some feature sections rely on bullets without a corresponding testable completion statement.
- Risk to the project: The agent and tester may disagree on what constitutes a complete feature.
- Recommended fix: Add concise acceptance criteria where they are genuinely missing. For unresolved costing and subscription decisions, the acceptance criteria must remain conditional on founder approval.
- Ownership: PRD.
- Action: Add testable criteria without approving pending decisions.
### ISS-12 — Repeated secret-handling instructions within AGENTS.md
- Category: Internal duplication / bloat.
- Risk: Low.
- Location: AGENTS.md, §3.2 lines 61–63 and §4 line 76.
- Exact quotation: “Never expose secrets or include them in commits, logs, screenshots, or generated documentation.”
- Problem: The same safeguard is already covered in the secrets section.
- Risk to the project: Minor context bloat and unnecessary repetition.
- Recommended fix: Keep the complete rule in the security section and remove the repeated line from permissions.
- Ownership: AGENTS.md.
- Action: Consolidate.
### Additional issues found and addressed
### ISS-13 — Account deletion appears in functional requirements but its pilot status is unclear
- Category: Scope ambiguity.
- Risk: Medium.
- Location: PRD.md, §4 A6, lines 493–509; §3, lines 393–417; Gate E, lines 2089–2096.
- Exact quotation: “User can find account deletion settings.”
- Problem: Account deletion is described as a feature, but the policy is unresolved and the release gate places its approval before public launch. Its closed-pilot status was not explicit.
- Fix applied: Added it to the proposed deferrals and created OQ-025 and Gate H. The founder must confirm whether it is required during the pilot.
### ISS-14 — Notification triggers are vague and lack a founder decision
- Category: Ambiguity / gap.
- Risk: Medium.
- Location: PRD.md, §4 J1, lines 1022–1032.
- Exact quotation: “Successful sale or purchase where useful.”
- Exact quotation: “Outstanding customer or supplier payment reminders, according to approved trigger rules.”
- Problem: The notification types and their triggers are not sufficiently defined.
- Fix applied: Low-stock notifications remain the MVP baseline. Added OQ-024 and Gate G for the other notification types.

## 4. Recommended fixes ranked by risk
### Applied to revised documents
| Priority | Fixes |
| --- | --- |
| High | Add missing release gates for CSV import/export and purchasing decisions; distinguish pilot and public-launch backup requirements; clarify stock-state ambiguity; correct the agent's script approval boundary. |
| Medium | Remove duplicated product rules from AGENTS.md; clarify document conflict resolution; make CSV export, account deletion and optional notification scope explicit; add missing acceptance criteria. |
| Low | Remove repeated secret-handling instructions and consolidate repeated financial definitions. |

There were no issues I classified as Critical.
### Founder decisions deliberately left unresolved
I did not approve any new product decisions on your behalf.

The revised PRD explicitly preserves these decisions for you:
- Stock-state and damaged/missing-stock treatment.
- Purchase costing and ancillary purchase costs.
- Unassigned purchase balances.
- CSV partial-import behaviour.
- CSV export inclusion in the pilot.
- Non-low-stock notification types and triggers.
- Account deletion availability during the pilot.
- Backup frequency and recovery targets.
- All other existing open questions and release gates.
The new questions are OQ-023, OQ-024 and OQ-025. They are documentation additions, not approved product decisions.

## 5. Cleaned-up documents
### Stockwise PRD — Harmonised

*Revised*

Complete Markdown · 2,258 lines · Original 15 main sections preserved

Includes corrected ownership references, additional acceptance criteria, clarified scope decisions and eight release gates.
- **Download harmonised PRD.md**

### Stockwise AGENTS.md — Harmonised

*Revised*

Complete Markdown · 111 lines

Retains the five-layer structure and approved stack while tightening agent permissions, workflow and document authority.
- **Download harmonised AGENTS.md**

## 6. Short change log
| Document | Change | Reason |
| --- | --- | --- |
| PRD.md | Added OQ-023–025 and Gates F–H | Make unresolved implementation decisions visible and enforceable |
| PRD.md | Clarified stock-state and backup requirements | Reduce ambiguity around stock integrity and release readiness |
| PRD.md | Added missing Done When criteria | Improve implementation and testing clarity |
| PRD.md | Consolidated financial definitions | Maintain one canonical definition |
| PRD.md | Clarified pilot scope for export, notifications and account deletion | Prevent accidental scope assumptions |
| AGENTS.md | Updated document conflict handling | Apply ownership before asking the founder |
| AGENTS.md | Refined missing-script instructions | Avoid unnecessary implementation blockers |
| AGENTS.md | Removed duplicated product rules | Keep product authority in the PRD |
| AGENTS.md | Improved PRD cross-references | Make the agent's source of truth easier to follow |

## 7. Final verification report

- [x] Every major topic has a clear owner.
- [x] Product requirements and business rules remain in the PRD.
- [x] Agent instructions remain in AGENTS.md.
- [x] Duplicated business rules have been removed or replaced with references.
- [x] Identified conflicts and ambiguities have been resolved or explicitly flagged.
- [x] Founder decisions remain unapproved until confirmed.
- [x] No confirmed requirements were intentionally removed.
- [x] No new product decision was silently approved.
- [x] Document paths and cross-references are consistent.
- [x] Both documents were checked against each other after revision.


> Final assessment: The revised documents now have a clearer separation of authority. The remaining uncertainty is primarily in Stockwise's product decisions, not in the relationship between the two documents.
