# OctoAcme Project Management Docs

This folder centralizes OctoAcme project management process documents and provides a brief summary of the core processes used across projects. Use this README as the single landing page for process guidance, onboarding, and contribution instructions.

## Summary of Project Management Processes

OctoAcme follows an iterative, outcome-driven project approach:

- Initiation: capture the idea, align stakeholders, and create a Project One-pager (problem, goal, success metrics, stakeholders, timeline).
- Planning: break approved initiatives into a prioritized backlog, estimate scope, define a Definition of Done, and prepare a release/milestone plan.
- Execution & Tracking: run work using a project board (Backlog → Ready → In Progress → In Review → QA → Done), use small PRs, hold daily standups, run weekly delivery syncs, and rely on CI checks for quality.
- Release & Deployment: prepare release notes, run pre-release checks and smoke tests, deploy via automated pipelines where possible, and have rollback/playbook ready for incidents.
- Retrospective & Continuous Improvement: run retros after sprints or incidents, capture action items, and track improvements in the backlog.
- Risk & Communication: maintain a Risk Register, escalate blockers through defined paths, and publish regular stakeholder updates.

## Links to Process Docs

- [Project Management Overview](docs/octoacme-project-management-overview.md) — concise intro to approach, roles, and artifacts.
- [Project Initiation Guide](docs/octoacme-project-initiation.md) — one-pager template and initiation checklist.
- [Project Planning](docs/octoacme-project-planning.md) — backlog, estimation, sprint planning, and risk management.
- [Execution & Tracking](docs/octoacme-execution-and-tracking.md) — team rhythm, workflows, QA, and reporting.
- [Release & Deployment Guide](docs/octoacme-release-and-deployment.md) — release types, deployment checklist, and rollback playbook.
- [Retrospective & Continuous Improvement](docs/octoacme-retrospective-and-continuous-improvement.md) — running retros and tracking action items.
- [Risk Management & Communication](docs/octoacme-risks-and-communication.md) — risk register, lifecycle, and templates.
- [Roles & Personas](docs/octoacme-roles-and-personas.md) — role definitions and responsibilities.

## How to propose updates

- Use the repository issue template "Add Content to Project Management Process Docs" (.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) to propose additions or edits.
- When adding a new document to docs/, also update this README with a short summary and a link.

## Ownership / Review
- Document owners should be listed in each process file if a single owner is accountable for maintenance.
- Major changes that affect multi-team workflows should be reviewed with stakeholders before merging.

---
