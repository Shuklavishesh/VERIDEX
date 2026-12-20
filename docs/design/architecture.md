# Veridex Technical Architecture

**Status:** Pending approval  
**Phase:** 0 — Workspace Initialization

## 1. Purpose

This document defines placeholders for the future Veridex architecture. No implementation architecture is approved at this stage.

## 2. Known Context

- OTT web testing agent
- Initial application: ReelDrama Web
- Pilot module: Login
- QA-only execution
- Proposed stack: Python, FastAPI, Uvicorn, Playwright, Pytest, Pydantic, SQLite, LLM, Jira REST API, Jenkins

## 3. Planned Design Areas

- API and orchestration service
- Browser automation adapter
- Test planning and traceability data
- LLM interaction and guardrails
- Secrets and configuration management
- Execution artifacts and auditability
- SQLite persistence strategy
- Jira integration
- Jenkins integration

## 4. Architectural Constraints

- No production target access
- No authentication or anti-bot bypass
- Human authorization for live test execution
- No secrets in source control or logs
- Dependencies introduced only for approved implementation needs

## 5. Open Architecture Decisions

- Component boundaries and deployment model
- Prompt and action control protocol
- State and retry model
- Browser session isolation
- Artifact retention
- Database schema and migration strategy
- Observability model
- Jira and Jenkins authentication mechanisms

## STR-001 · Draft — Pending Approval

20 December 2026 · Revision 1 · [PRD strategy](../requirements/PRD.md) · Phase 0 impact review

### Technical design evaluation plan

Evaluate at the design gate. No component is selected. Compare each candidate with a viable alternative and the cost of omitting it where feasible.

| Candidate | Comparison to investigate | Decision evidence |
|---|---|---|
| Python, FastAPI and Uvicorn | TypeScript on Node.js with Fastify | Team skills, API validation, browser job responsiveness and deployment burden |
| React and TypeScript | Vue with TypeScript | Review table usability, type safety and maintenance effort |
| Tailwind CSS and shadcn/ui | CSS modules and an accessible component library | Keyboard interaction, consistency and upgrade ownership |
| Playwright and Pytest | Selenium with Pytest or Playwright Test | Required browser coverage, isolated sessions, diagnostic quality and repeatability |
| Pydantic and OpenPyXL | JSON Schema validation and a compatible workbook reader | Malformed data handling, row diagnostics, memory and workbook fidelity |
| LLM structured outputs and controlled orchestration | Manual templates and an explicit rules workflow | Approved coverage, reviewer time, schema failures, privacy and cost |
| SQLite with future PostgreSQL migration | PostgreSQL from inception | Concurrent writes, backup and restore, migration validation and operational cost |
| Jenkins | Existing CI runner as a benchmark | Approval enforcement, protected secrets, reports and continuous regression value. Preserve Jenkins scope unless changed by approval. |
| Docker | Isolated native runtime | Browser compatibility, reproducibility, startup time and patching |
| Git | Existing organizational version control | Review history, access controls, CI compatibility and switching cost. Existing repository stays intact. |

For each option record version, review date, official documentation links, supported releases, maintenance activity, advisories, licensing and compatibility across runtime, OS, browsers and CI. Reject options that fail required security or compatibility checks. Compare implementation and upgrade effort, performance at agreed workload, cost and measurable QA benefit. Record uncertainty and rationale in the ADR before adoption. Defer benchmarks until authorized. Popularity alone provides no acceptance evidence.
