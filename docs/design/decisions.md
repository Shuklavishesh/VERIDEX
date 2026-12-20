# Veridex Architecture Decision Records

**Status:** Pending decisions  
**Phase:** 0 — Workspace Initialization

## ADR-0001: Workspace Bootstrap Strategy

- **Status:** Accepted for Phase 0
- **What:** Create a documentation-first repository structure without application code.
- **Why:** The PRD, FRD, and technical design are pending approval.
- **How:** Add governance documents, requirements placeholders, design placeholders, and QA documents while excluding sensitive and generated files.
- **When:** 20 December 2026.
- **Consequences:** Repository structure is ready for review, but implementation is intentionally blocked.

## ADR-0002: Git Repository State

- **Status:** Accepted
- **What:** Use the existing Git repository if initialized; do not reinitialize it unnecessarily.
- **Why:** Inspection confirmed Git was already initialized on the `main` branch with no commits.
- **How:** Retain repository metadata and create untracked workspace files.
- **When:** Phase 0.
- **Consequences:** Initial commit may be created only if authorized by repository workflow.

## ADR-0003: Master Blueprint

- **Status:** Pending
- **What:** Apply the Veridex Master Project Blueprint v0.2 when present.
- **Why:** It is the stated primary reference.
- **How:** Reconcile repository decisions against the approved blueprint after it is available.
- **When:** Before implementation design is finalized.
- **Consequences:** Workspace bootstrapping avoids assumptions not present in the blueprint or user request.

## Future Decision Template

- **Status:** Proposed / Accepted / Superseded / Rejected
- **What:** Decision summary
- **Why:** Business or technical reason
- **How:** Implementation approach
- **When:** Decision date or phase
- **Consequences:** Tradeoffs and follow-up work

## STR-001 · Draft — Pending Approval

20 December 2026 · Revision 1 · [PRD strategy](../requirements/PRD.md) · Phase 0 impact review

### ADR-0004 — Modular pilot (A–E)

**Status:** Pending

At design review, consider one application with separate project, authoring, execution, evidence and integration modules. Shared contracts limit duplicate logic and deployment effort. Revisit isolation if measured contention or security requirements demand it. No microservices, distributed agents, vector databases or additional infrastructure are proposed.

### ADR-0005 — Controlled AI assistance (A–C, E)

**Status:** Pending

Before approving orchestration, constrain AI to structured analysis and case proposals. Validate outputs against permitted actions and budgets. Bind approval to a revision and invalidate it on edits. Keep credentials outside model context. Fixed assertions determine verdicts so model variability cannot change outcomes. Review adds effort to measure against manual authoring.

### ADR-0006 — Reusable execution and storage (C–E)

**Status:** Pending

At design review, assess a common authorization check and execution contract for dashboard and Jenkins runs to prevent differing verdict rules. Link sanitized artifacts by immutable run ID. Evaluate SQLite for pilot simplicity and review PostgreSQL migration if measured write contention or recovery needs exceed agreed limits. Migration would require data reconciliation and rollback verification.
