# Veridex Non-Functional Requirements

**Status:** Pending approval  
**Phase:** 0 — Workspace Initialization

## 1. Purpose

This document reserves the location for approved non-functional requirements. Numeric targets and acceptance thresholds must be approved before implementation.

## 2. Known Constraints

- Runtime platform: macOS
- Primary language: Python
- QA target must remain separate from production
- Sensitive credentials and session data must not be committed
- Dependencies should remain necessary and explicitly justified

## 3. Requirement Areas to Define

- Availability and recovery
- Performance and execution duration
- Scalability and concurrency
- Security and secrets management
- Accessibility
- Browser compatibility
- Observability and audit logging
- Data retention and privacy
- Maintainability and portability
- Reliability and retry boundaries
- Compliance and operational controls

## 4. Acceptance Rule

No numerical service level, latency, throughput, retention, or availability requirement is assumed in Phase 0.

## STR-001 · Draft — Pending Approval

20 December 2026 · Revision 1 · [PRD strategy](../requirements/PRD.md) · Phase 0 impact review

### Pending quality analysis

- A–C — Measure keyboard task completion, trace completeness, import reconciliation and repeatability using the PRD pilot measures.
- B/E — Compare review effort, latency, tokens and cost on matched inputs. Agree on budgets and safe handling of invalid or excessive output.
- C–E — Review QA isolation, authentication, least privilege, evidence redaction and retention. Define failure recovery without hiding earlier attempts.
- D/E — Establish expected suite size, concurrent runs and artifact volume. Measure throughput, resource use and storage contention before scaling. Assess module changes through regression impact and portability checks.
