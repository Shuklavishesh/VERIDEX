# AGENTS.md — Veridex Development Instructions

## Purpose

These instructions apply to AI agents and engineers working in this repository.

## Mandatory Workflow

1. Follow SDLC and STLC.
2. Inspect the workspace and existing files before changes.
3. Use the Veridex Master Project Blueprint v0.2 as the primary reference when available.
4. Do not invent missing business requirements.
5. Explain the **What, Why, How, and When** for important implementation decisions.
6. Keep each implementation phase scoped and stop for approval before the next phase.

## Security and Testing Rules

- Never test the production environment.
- Use only approved QA environments and authorized test accounts.
- Do not bypass CAPTCHA, Cloudflare, MFA, or authentication mechanisms.
- Never commit credentials, tokens, cookies, secrets, browser profiles, or session data.
- Redact sensitive values from logs and documentation.
- Do not perform live application testing until explicitly approved.

## Current Development Boundary

Phase 0 is complete only when the workspace structure and governance documents exist. Do not implement FastAPI, Playwright automation, database models, LLM behavior, or Jira/Jenkins integrations unless the required design is approved and the next phase is authorized.

## Change Discipline

- Do not overwrite existing files.
- Preserve approved requirements and decisions.
- Make the smallest change necessary for the requested phase.
- Use clear, traceable filenames and paths.
- Document assumptions and mark unresolved items explicitly.
- Do not install dependencies unless implementation explicitly requires them.
- Record prerequisites, commands, and blockers in final summaries.

## Documentation Standards

- PRD and FRD must separate confirmed facts from pending decisions.
- Architecture documents must identify scope, constraints, and open questions.
- Test documentation must trace artifacts to approved requirements.
- All status fields may use: `Approved`, `Pending`, `Blocked`, or `Not Started`.

## Suggested SDLC/STLC Sequence

1. Requirements review and approval.
2. Architecture and design approval.
3. Test planning and traceability approval.
4. Implementation in approved increments.
5. Unit and integration verification.
6. QA execution against authorized environments.
7. Defect triage and controlled retesting.
8. Release readiness review.

No later sequence step is authorized merely by completing a prior documentation step.
