# Veridex

Veridex is an AI-assisted web testing agent designed for OTT applications.

## Project Scope

- **Initial application:** ReelDrama Web
- **QA environment:** https://qa.reeldrama.com/
- **Pilot module:** Login
- **Operating system:** macOS
- **IDE:** VS Code with Codex

## Proposed Technology Stack

Python, FastAPI, Uvicorn, Playwright, Pytest, Pydantic, SQLite, an LLM integration, Jira REST API, and Jenkins.

## Repository Purpose

This repository will contain the approved requirements, architecture, test strategy, implementation, and automation artifacts for Veridex.

## Current Phase

**Phase 0 — Project Workspace Initialization**

The PRD, FRD, and technical design are pending approval. This workspace currently establishes governance and documentation structure only. No application implementation or live testing is part of Phase 0.

## Mandatory Boundaries

- Follow SDLC and STLC.
- Use the Veridex Master Project Blueprint v0.2 as the primary reference when available.
- Do not invent missing business requirements.
- Do not bypass CAPTCHA, Cloudflare, or authentication mechanisms.
- Never test the production environment.
- Do not expose credentials or sensitive information.
- Do not begin FastAPI implementation or live application testing without approval.

## Documentation

- `docs/requirements/PRD.md` — product requirements
- `docs/requirements/FRD.md` — functional requirements
- `docs/requirements/NFR.md` — non-functional requirements
- `docs/design/architecture.md` — technical architecture
- `docs/design/decisions.md` — architecture decision records
- `docs/qa/RTM.md` — requirements traceability matrix
- `docs/qa/test_plan.md` — test plan

## Repository Status

Git is initialized. Source code and executable test infrastructure are intentionally not created in Phase 0.
