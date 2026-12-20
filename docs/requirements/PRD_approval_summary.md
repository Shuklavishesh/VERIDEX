# Veridex | PRD approval preparation

**Draft — Pending Approval**  
**Status:** Pending  
20 December 2026 · Summary revision 1 · VER-006 follow-up · [PRD revision 2](PRD.md) · [Review](PRD_review.md)

**Recommendation — hold approval.** Product scope is documented, but the owner cannot yet determine whether a Login result is correct or whether an imported case survived conversion. Resolve the pilot decisions below before signing a specific revision. No recommendation here changes the PRD.

## Vision and business objective

Help OTT QA teams turn source requirements and existing test cases into reviewed, repeatable browser checks. Reduce authoring and review effort while preserving coverage. Give engineers enough evidence to distinguish a product defect from a blocked run. Start with ReelDrama Web Login at `https://qa.reeldrama.com/`. This identifies the pilot target only.

## Product and module coverage

The [PRD §7 register](PRD.md#7-consolidated-requirement-register) contains the individual proposed checks. These groups cover STR-001 A–E. The scope labels below are proposed.

| Delivery | Records | User capability and boundary |
|---|---|---|
| MVP | PR-01, PR-02, PR-03 | Manage versioned PRD and FRD sources, trace AI questions to specific passages and resolve ambiguities before authoring. Measure effort against equivalent manual work. Direct file formats remain open. |
| MVP | PR-06, PR-07, PR-08 | Preview Excel mappings, reconcile rows and duplicates, and validate proposed JSON conversion. Compare imported cases with generated positive, negative, boundary and edge proposals. Review applicability and exclusions against the source. |
| MVP | PR-09, PR-14, PR-25 | Configure project, QA environment and build. Use isolated authorized accounts with known starting states. Stop automation on authentication challenges. |
| MVP | PR-10, PR-11 | Review cases, approve a revision and inspect requirement coverage in the traceability matrix. Show uncovered sources. Run permission is independent. |
| MVP | PR-12, PR-13, PR-15 | Constrain agent actions and budgets. Validate structured suggestions before use. Execute approved checks with a proposed Playwright runner and compare real observations with fixed expectations. AI cannot decide the verdict. |
| MVP | PR-16, PR-17 | Capture redacted evidence, compare expected and actual behavior and draft a defect for a reviewer-confirmed discrepancy. An interruption supplies no pass or fail verdict. |
| MVP | PR-21 | Provide a professional dashboard with consistent project and build context, settings, requirements, Excel preview, AI suggestions, review, traceability, execution progress, evidence and defects. Make next actions and blocked reasons clear. Support keyboard navigation. |
| MVP | PR-23, PR-24, PR-26 | Demonstrate the full workflow, disclose cost and repeatability, and assess whether changing a browser adapter affects unrelated workflows. |
| Post-MVP | PR-04, PR-05 | Ingest and link Jira issues by key and revision. Associate sanitized screenshots with their sources and flag uncertainty. Jira writes require a separate decision. |
| Post-MVP | PR-18, PR-19, PR-20 | Link retests to defects and fix builds, retain prior attempts, select approved regression suites, and publish authorized Jenkins run reports. Add PR-21 trends with drill-down. Deployment is unspecified. |
| Future | PR-22 | Establish reuse across a second authorized OTT application with separate sessions and data. |
| Excluded | PR-27 | Prohibit production, unauthorized runs and bypass of authentication, CAPTCHA, MFA or Cloudflare across every path including CI. |

### Integrity and security

[Governance](../../AGENTS.md) requires separate live authorization and prohibits committing credentials, cookies, profiles or session data. Redact sensitive content in logs and evidence. Treat uploaded documents, workbooks and page content as untrusted. Manual completion of the behavior under assessment cannot prove automated Login success.

The VER-008 brief raises additional concerns for owner review. Preserve original case IDs, permitted field values and source history through conversion. Keep secrets outside shared artifacts. Reject unsafe or corrupt inputs, explain AI recommendations, handle invalid or timed-out responses explicitly, and never silently change test intent or assertions through locator recovery. Review responsive layouts, accessibility and clear errors with the dashboard. These are candidate safeguards. No benchmark, technology selection or NFR approval follows from this summary.

## Proposed business acceptance

| Outcome | Evidence required after authorization |
|---|---|
| Import accountability | Reconcile 100% of non-header rows as imported, duplicate or rejected with source row and exclusion reason. Separately compare accepted values to the approved mapping. Counts alone cannot establish fidelity. |
| Traceability | Follow 100% of reported runs from source and case revisions through approval to sanitized evidence. List uncovered requirements separately. |
| Control integrity | Zero unauthorized starts, stale approvals used or exposed secrets in reviewed records. Any occurrence blocks acceptance. |
| Correctness and repeatability | Review expected results against confirmed Login rules first. Require identical assertion outcomes across three completed authorized repeats with unchanged build, starting state and inputs. Preserve interruptions separately. |
| AI value | Lower median authoring plus review minutes per approved case on matched scope without loss of reviewer-confirmed coverage. Disclose calls, tokens and cost per approved case. |
| Usability | Each pilot reviewer independently locates the assigned result's source and supporting evidence. |

Record sample, build, counts and exclusions. Empty samples remain unevaluated. These are proposed measures, with no observed results.

**Hackathon demonstration.** After separate authorization, analyze real Login text, reconcile an authorized workbook, generate a case for a confirmed gap, review and approve the revision, verify run permission, execute in QA and report the build, timestamps, observations, evidence and coverage. Show a defect only for a real reviewed mismatch. If blocked, report the interruption. Never present simulations as execution evidence.

## Owner decision register

IDs extend the review's G01–G14 references. Each row is Pending. Options are proposals. A decision to defer must identify the affected scope and when it will be reconsidered.

| Question ID | Affected records | Decision required | Options | Recommendation | Impact or risk |
|---|---|---|---|---|---|
| G01a | All | Which Blueprint and who signs? | Owner supplies v0.2 directly or names its custodian and a delegated approver | Obtain v0.2 and record named authority and clause differences before sign-off | Missing source prevents alignment claims |
| G01b | PR-01 | How should QA measure time saved? | Matched existing records or a timed manual comparison | Use timed matched work including review, with QA agreeing sample and timing rules | Unmatched workloads distort savings |
| G02a | PR-02, PR-03 | Which source formats and model inputs are allowed? | Reviewed excerpts or direct ingestion of named formats | Confirm supported formats and sanitized fields with owners. Use excerpts only if direct intake is explicitly deferred | Changes MVP scope and disclosure risk |
| G02b | PR-05 | When may screenshots inform cases? | Defer or accept sanitized reviewer-confirmed images now | Defer intake until redaction and uncertainty review are defined | Prevents unsupported visual assumptions |
| G03a | PR-06, PR-15 | Which Login states and observable signals establish success or failure? | One confirmed journey or multiple documented account states | Product supplies expected signals for each permitted state. Limit execution to confirmed states | No trustworthy verdict without these facts |
| G03b | PR-06 | Who validates generation and exclusions? | QA reviewer or joint QA and product review | QA checks all four categories and escalates ambiguous rules to product | Reduces invented cases and missed boundaries |
| G04a | PR-07 | Which workbook, fields and duplicate rule apply? | Fixed template or configurable mappings | Start with one approved sample and explicit ID, field and duplicate rules. Flag conflicts for review and reject unsafe workbooks | Prevents lost cases and silent overwrites |
| G04b | PR-08 | Who consumes JSON and how is fidelity checked? | Internal conversion, external interchange or defer | Confirm consumer first. For internal use agree schema and compare each permitted value and ID to its source | Avoids incompatible exports and silent data loss |
| G05a | PR-09, PR-25, PR-27 | Who provisions accounts and sets attempt and reset limits? | Dedicated accounts or controlled sequential reuse | QA owner provides isolated accounts, permitted states, attempt limits and reset procedure before use | Controls lockout and session leakage |
| G05b | PR-14, PR-15 | What happens after a challenge? | Stop attempt or permit separately authorized prerequisite handoff | Stop pilot attempt and record interruption. Define a future resume point only outside the tested behavior | Protects Login verdict integrity |
| G06 | PR-10, PR-11 | Who approves cases and runs, and when does approval expire? | Same authorized person with distinct decisions or separate roles | Name both authorities. Bind coverage to reviewed revisions and require reassessment after source or case edits | Prevents stale or unauthorized runs |
| G07a | PR-12, PR-24 | What happens on invalid AI output, timeout or unstable locator? | Stop for review or allow bounded retry of unchanged action | Stop for review initially. Preserve attempts and forbid silent assertion or intent changes | Avoids hidden failures and cost escalation |
| G07b | PR-24 | Which workload, concurrency and spend limits apply? | Single-session baseline or representative concurrent sample | Begin with a named single-session workload and owner-approved spend cap. Establish limits from later authorized measurements | Prevents unsupported scale and cost claims |
| G08a | PR-13, PR-26 | Are Python and Playwright mandatory? | Bind either explicitly or retain candidates | Keep candidates pending design unless owner confirms a constraint. Resolve Python wording in downstream records only when authorized | NFR calls Python a constraint while PRD proposes it |
| G08b | PR-13 | Which browsers and versions are in scope? | One named browser version or agreed matrix | QA names the pilot version and build before making compatibility claims | Limits interpretation of results |
| G09a | PR-04, PR-17 | What Jira permissions and mappings are needed? | Read and link or controlled writes | Defer to Post-MVP and start read-only with approved fields | Avoids unintended or duplicate issues |
| G09b | PR-20 | When and how may Jenkins trigger runs? | MVP or later, manual or scheduled triggers | Retain Post-MVP continuous testing. Define trigger authority, expiry, secret ownership and artifact policy before scheduling. Stop unattended challenges | Prevents CI bypassing live authorization |
| G10 | PR-16 | Which evidence, viewers and retention apply? | Redacted metadata only or restricted sanitized captures too | Security owner specifies allowlisted artifacts, viewers, redaction checks and retention before capture | Avoids exposing tokens and personal data |
| G11a | PR-17 | Who confirms defects and what must a draft include? | QA confirmation or joint triage | QA verifies mismatch, build, expected and actual behavior and evidence before drafting | Prevents interruptions becoming defects |
| G11b | PR-18, PR-19 | Which retests and suites run on a fix build? | Targeted selection or full approved suite | Defer selection to Post-MVP. Link targeted retests to named builds and preserve history | Balances cost and regression coverage |
| G12 | PR-21 | Which users, tasks and accessibility expectations define usable? | Reviewer pilot or broader role study | Name pilot reviewers and verify import, review and evidence lookup by keyboard on agreed layouts. Define analytics denominators later | Makes usability review observable |
| G13 | PR-22, PR-26 | What proves maintainability and portability? | Adapter change review or second application trial | Review adapter impact first. Name and authorize a second application before claiming reuse | Avoids speculative infrastructure |
| G14 | PR-23 | Who supplies demo inputs and what if coverage is complete? | Select another approved gap or disclose incomplete demo | Assign product source, QA workbook, build, account, reviewer and run authority. Use alternate authorized scope only for a genuine gap | Prevents fabricated coverage and evidence |

## Completeness and approval gate

All 27 records are represented. The PRD proposes 20 MVP, five Post-MVP, one future and one excluded record. The review's two covered, 21 partial and four missing counts describe revision 1. Revision 2 lists the four previously absent capabilities as review candidates (PR-03, PR-05, PR-08, PR-22). Listing them does not confirm business need. No owner dispositions were located.

Before approval, reconcile Blueprint v0.2, resolve pilot scope and acceptance decisions, and record explicit deferrals with owners and milestones. A later benchmark or actual demo is not required to review the PRD. Record the revised document, approver, date and decision separately. No downstream work is authorized.

Sources reviewed include the PRD and review above, [README](../../README.md), governance, [decisions](../design/decisions.md), [architecture](../design/architecture.md), existing [FRD](FRD.md), [NFR](NFR.md), [RTM](../qa/RTM.md), [test plan](../qa/test_plan.md), strategy, VER-006 and VER-008 briefs. Blueprint v0.2 was unavailable.
