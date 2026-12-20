# Veridex Functional Requirements Document

**Status:** Pending approval  
**Phase:** 0 — Workspace Initialization

## 1. Purpose

This document reserves the location for approved functional requirements. It contains no implementation behavior not yet confirmed.

## 2. Known Pilot Context

- Application under test: ReelDrama Web
- Pilot module: Login
- Environment: QA only

## 3. Functional Requirements

No functional requirements are specified yet. The approved FRD must define behavior, inputs, outputs, preconditions, exceptions, and acceptance criteria.

## 4. Mandatory Functional Constraints

- CAPTCHA, Cloudflare, MFA, and authentication controls may not be bypassed.
- The agent may operate only on explicitly authorized QA targets.
- Credentials must be externalized and never written to source or logs.
- Live browser execution requires separate phase approval.

## 5. Open Inputs

- Login journey steps
- Valid, invalid, locked, expired, and other agreed account states
- UI element stability and locator strategy
- LLM-assisted behaviors and human approval boundaries
- Jira defect workflow and required fields
- Jenkins trigger and report requirements

## STR-001 · Draft — Pending Approval

20 December 2026 · Revision 1 · [PRD strategy](../requirements/PRD.md) · Phase 0 impact review

### Pending functional analysis

The strategy brief establishes requested capabilities. Detailed behavior remains open.

- A — Define project and settings permissions, requirement versioning and how reviewers resolve AI questions.
- B — Specify workbook schema, row errors, duplicate handling, generation provenance, rejection and reapproval after edits.
- C — Define RTM navigation, run eligibility, interruption handling, assertion evidence and defect draft fields.
- D — Define regression selection, Jenkins triggers, Jira synchronization direction and analytics denominators.
- E — Specify permitted actions, stop conditions and human escalation for invalid model output or access challenges.
