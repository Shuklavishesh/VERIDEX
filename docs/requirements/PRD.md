# Veridex Product Requirements Document

**Draft — Pending Approval**  
**Status:** Pending  
**Phase:** 0 — Workspace Initialization

## 1. Document Purpose

This draft consolidates the ReelDrama Login pilot and separates established constraints from proposals. See the [VER-006 review](PRD_review.md) for unresolved decisions and approval criteria.

## 2. Known Product Context

- Product: Veridex AI-assisted web testing agent
- Initial application: ReelDrama Web
- QA environment: `https://qa.reeldrama.com/`
- Pilot module: Login
- Target users: QA and engineering stakeholders

## 3. Proposed Technology Context

The proposed stack includes Python, FastAPI, Uvicorn, Playwright, Pytest, Pydantic, SQLite, LLM integration, Jira REST API, and Jenkins. Adoption of any component remains subject to design approval.

## 4. Out of Scope for Current Phase

- Production testing
- CAPTCHA or Cloudflare bypass
- Authentication mechanism bypass
- Credential disclosure
- FastAPI implementation
- Live application testing

## 5. Requirements

### STR-001 — Product engineering and technology strategy

**Status:** Pending

Source — stakeholder strategy brief, 20 December 2026. The pilot context above and repository safety rules are established. The following product scope, sequencing and targets await approval. Blueprint v0.2 was unavailable at registration.

Veridex shall apply modern quality engineering practices to OTT web QA. A reviewer should be able to follow a requirement from its source through a human decision to a reproducible browser result. Use AI where it reduces analysis or authoring effort. Keep execution and verdicts deterministic. Assess security, scalability, maintainability and operating cost before expanding the pilot.

### Proposed dashboard and delivery order

Use a shared project, environment and build context. Show the next permitted action, reasons for blocked actions and links back to source records. Support keyboard navigation and readable text labels for outcomes. Keep approval state separate from execution outcome.

| ID | Priority and workspace | Reviewer workflow and value |
|---|---|---|
| STR-001-A | P0 · Projects, requirements and settings | Select a project, configure authorized QA scope, version the source and review AI-identified ambiguities before authoring. Prevent work against the wrong build or unresolved expectations. |
| STR-001-B | P0 · Excel import, AI generation and review | Preview mappings and rejected rows. Compare generated coverage with imported cases, resolve duplicates and approve a specific revision. Preserve origin to avoid duplicate work. |
| STR-001-C | P0 · RTM, execution, evidence and defect reporting | Inspect coverage gaps, run approved revisions, compare expected and observed behavior and prepare a redacted defect report for a verified discrepancy. |
| STR-001-D | P1 · Regression, Jenkins, Jira and QA analytics | Reuse stable approved suites in continuous testing, link requirements and defects to Jira, and drill from build trends to individual runs. Resolve trigger, permissions and metric definitions first. |
| STR-001-E | P0 · Engineering controls across workspaces | Bound agent actions and resource use, isolate authenticated sessions and reuse browser, validation and reporting components. Avoid infrastructure without measured need. |

P0 supports a trustworthy demonstration. P1 depends on repeatable runs and integration access. These priorities do not authorize delivery.

### Proposed success measures

Evaluate after authorization. Record raw counts, sample size, build and exclusions. An empty denominator leaves a measure unevaluated.

| Measure | Proposed pilot threshold and method |
|---|---|
| Import accountability | Reconcile 100% of non-header data rows to imported, duplicate or rejected records with row numbers and reasons for exclusions. |
| Traceability | For 100% of reported executions, follow source revision → reviewed case revision → approval → run → sanitized evidence. Report uncovered requirements separately. |
| Control integrity | Zero unauthorized starts, stale approvals used or exposed secrets across reviewed pilot records. Any occurrence blocks acceptance. |
| Repeatability | Three authorized repeats under unchanged build, account starting state and inputs produce identical assertion outcomes. Record interruptions separately and require three completed runs. |
| AI value | Compare median authoring plus review minutes per approved case against manual work on matched scope. Target lower time with no loss of reviewer-confirmed coverage. Record model calls, tokens and cost per approved case. |
| Usability | Each pilot reviewer can locate the source and supporting evidence for an assigned result without facilitator assistance. |

### ReelDrama Web Login demonstration plan

1. After separate live authorization, confirm QA build, approved account, browser, source requirement and authorized workbook. Analyze the actual Login text with the reviewer. Resolve ambiguities and record the approved observable outcome before proceeding.
2. Import real workbook rows, reconcile counts and show their source links. Generate a complementary case for a reviewer-confirmed gap. If no gap exists, obtain suitable approved scope before claiming additional coverage.
3. Show imported and generated cases in the RTM. Have a designated reviewer check expectations and approve executable revisions. Confirm run permission separately.
4. Execute approved cases on the named QA target in isolated sessions. Compare actual browser observations with fixed assertions. Stop on access challenges, missing permissions or unavailable QA and record the interruption.
5. Present the actual build, timestamps, case IDs, expected and observed outcomes, sanitized captures and coverage in the report. Link genuine discrepancies to defect drafts. A blocked attempt cannot establish a verdict. Never substitute simulated evidence or manufacture a failure.

### Impact and unresolved risks

| Exposure | Required input or mitigation before approval |
|---|---|
| Incorrect Login verdicts or account lockout | Product and QA must confirm journey boundaries, account states, allowed attempts, reset procedure and observable outcomes. |
| Sensitive Excel, prompt or browser data | Security must define permitted fields, model processing boundaries, retention, access and redaction. Treat workbook and page content as untrusted input. |
| Cost, latency and unstable runs | Agree on workload, browser matrix, concurrency, model budget, retry limits and baseline sample before setting service targets. Preserve every attempt. |
| Integration side effects | Confirm Jira field mapping, write authority, Jenkins credentials ownership and permitted triggers before connecting either service. |

### Revision history and gates

20 December 2026 · Draft revision 1 · Registered STR-001 and A–E, proposed priorities, measures and demo. Related changes cover FRD, NFR, RTM, architecture and ADR-0004–0006. See [decision records](../design/decisions.md).

- [ ] Confirm ownership, reconcile Blueprint v0.2 when available and approve requirements, priorities, measures and pilot scope.
- [ ] Separately authorize design work and review technology evidence and architecture before adoption.
- [ ] Approve test plan, traceability, data handling and execution prerequisites.
- [ ] Explicitly authorize each implementation increment and its verification.
- [ ] Obtain separate live QA approval for the specific target, accounts and demo scope. Review actual evidence before release decisions.

## 6. Open Inputs

- Approved PRD and acceptance criteria
- In-scope and out-of-scope user journeys
- Pilot login success/failure behavior
- Authorized test data and account provisioning process
- Supported browsers and environments
- Product ownership and approval authority

## 7. Consolidated requirement register

20 December 2026 · Draft revision 2 · VER-006 added review IDs, source mapping, proposed acceptance checks and decision references. STR-001 remains the parent strategy. These rows refine its scope without changing existing RTM IDs. All proposals are Pending. Governance exclusions remain binding.

Sources A–E refer to STR-001 groups in §5. R = [README](../../README.md), G = [AGENTS](../../AGENTS.md), TP = [test plan](../qa/test_plan.md), 4–6 = [ADR-0004 through ADR-0006](../design/decisions.md). V denotes the VER-006 review brief only. Coverage describes revision 1 against that brief. Missing items are candidates for discussion only. Partial rows include proposed clarifications beyond their sources.

MVP — Mandatory for the proposed pilot if accepted. Post-MVP — Enhancement. Future — Expansion. Out of Scope — prohibited activity. PR-21 covers the MVP interface with analytics deferred under STR-001-D. PR-27 excludes the actions themselves and requires enforcement from the outset. JSON is a candidate representation, independent of structured model output.

| ID | Capability | Primary class | Proposed scope | Source | Coverage | Proposed acceptance check | Review |
|---|---|---|---|---|---|---|---|
| PR-01 | QA value | Business | MVP | A/B | Partial | Compare authoring and review effort at equal confirmed coverage using §5 measures. | G01 |
| PR-02 | AI requirement analysis | Functional | MVP | A | Partial | Trace each ambiguity to a source revision and show reviewer disposition before use. | G02 |
| PR-03 | PRD and FRD ingestion | Functional | MVP | V | Missing | For each accepted format preserve document revision and section or explain rejection. | G02 |
| PR-04 | Jira ingestion and linking | Integration | Post-MVP | D | Partial | Retrieve the selected issue revision and preserve its key without unintended writes. | G09 |
| PR-05 | Screenshot ingestion | Functional | Post-MVP | V | Missing | Associate sanitized input with its source and flag uncertain interpretation for review. | G02 |
| PR-06 | Positive, negative, boundary and edge generation | Functional | MVP | B | Partial | Map proposals to each applicable category and approved expectation. Explain exclusions without inventing rules. | G03 |
| PR-07 | Excel import | Functional | MVP | B | Partial | Reconcile every data row under §5 including duplicates and invalid rows. | G04 |
| PR-08 | Structured JSON conversion | Functional | MVP | V | Missing | Validate against an agreed schema and report invalid fields with source references. | G04 |
| PR-09 | Test data management | Operational | MVP | E/TP | Partial | Verify authorized account state before use and record reset or quarantine without credentials. | G05 |
| PR-10 | Traceability | Product | MVP | C | Covered | Apply §5 traceability measure and list uncovered source revisions. | G06 |
| PR-11 | Human approval | Functional | MVP | B/5 | Partial | Reject an edited case until reviewed again and require separate run authority. | G06 |
| PR-12 | Controlled orchestration | Functional | MVP | E/5 | Partial | Stop disallowed actions and exhausted budgets without changing verdicts. | G07 |
| PR-13 | Browser execution with proposed Playwright | Integration | MVP | C/R | Partial | Execute only approved revisions on the permitted QA build and record browser and outcome. | G08 |
| PR-14 | Authentication and CAPTCHA | Security | MVP | G/V | Partial | A challenge stops automation. Record interruption without secrets or bypass. Resume rules remain open. | G05 |
| PR-15 | Expected versus actual | Functional | MVP | C | Partial | Record both observations against a fixed expectation and distinguish interrupted attempts from mismatches. | G03 |
| PR-16 | Evidence collection | Security | MVP | C/TP | Partial | Verify required test plan §7 metadata and redaction before report access. | G10 |
| PR-17 | Defect identification and reporting | Functional | MVP | C | Partial | Trace a reviewed mismatch to a sanitized draft with expected and actual behavior and evidence. | G11 |
| PR-18 | Defect retesting | Operational | Post-MVP | TP | Partial | Link a new result on the fix build to the original defect without replacing history. | G11 |
| PR-19 | Regression | Operational | Post-MVP | D | Partial | Show the approved suite revision and reconcile selected cases with outcomes and interruptions. | G11 |
| PR-20 | Jenkins continuous testing | Integration | Post-MVP | D/6 | Partial | An unauthorized trigger starts no run. An authorized build links to its report. | G09 |
| PR-21 | Dashboard and analytics | UX | MVP | A–D | Partial | Verify §5 reviewer navigation by keyboard. Trace a later analytics count to its contributing runs. | G12 |
| PR-22 | Multi-OTT adaptability | Product | Future | V/R | Missing | Demonstrate reuse on a separately approved second application without sharing sessions or data. | G13 |
| PR-23 | Hackathon demonstration | Operational | MVP | A–E | Partial | Complete the §5 sequence with authentic artifacts and no simulated verdicts. | G14 |
| PR-24 | Reliability and efficiency | Non-functional | MVP | E | Partial | Apply §5 repeatability measure and disclose interruptions, duration and model cost. | G07 |
| PR-25 | Project settings and isolation | Security | MVP | A/E | Partial | Display active build and environment and prevent one project from using another session. | G05 |
| PR-26 | Maintainability | Non-functional | MVP | E/4 | Partial | Review a proposed adapter change for effects on unrelated workflows and shared contracts. | G13 |
| PR-27 | Production, bypass and unauthorized runs | Security | Out of Scope | G | Covered | Exclude these actions from every execution path including CI. | G05 |

The demo remains conditional on an approved Login oracle, meaning the observable condition used to decide the result. Manual completion of the behavior being assessed cannot establish an automated Login verdict. See G05 before interpreting an interrupted attempt.
