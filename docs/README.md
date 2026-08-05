# OctoAcme Project Management Docs

This folder contains the canonical OctoAcme project management process documents used to onboard contributors, run projects, and keep delivery predictable and transparent.

## Overview
OctoAcme follows a lightweight, outcome-driven lifecycle that moves work from initiation into planning, execution, and continuous improvement. New initiatives start with a Project One‑pager that documents the problem, objective, success metrics, stakeholders, and an initial timeline. Planning turns approved initiatives into a prioritized backlog with clearly defined acceptance criteria, estimates, a Definition of Done, and a risk register to capture dependencies and mitigations.

Execution relies on a board-driven workflow (Backlog → Ready → In Progress → In Review → QA → Done) and a PR-centric engineering process. Pull requests should be small, include issue links and acceptance criteria, and pass automated CI checks (tests, linting, security scans) before review. Regular team rhythms — daily standups, weekly delivery syncs, demos, and PM–PdM alignment meetings — ensure progress is visible and blockers are escalated according to the documented paths.

Quality and release practices emphasize automation and safety: unit, integration, and smoke tests; security scanning in CI; manual QA where needed; and a deployment checklist that includes staging verification, post‑deploy checks, and rollback plans. Retrospectives and incident reviews convert learnings into a few focused action items tracked in the backlog so improvements are measurable and sustained.

## Docs (relative links)
- docs/octoacme-project-management-overview.md
- docs/octoacme-project-initiation.md
- docs/octoacme-project-planning.md
- docs/octoacme-execution-and-tracking.md
- docs/octoacme-risks-and-communication.md
- docs/octoacme-release-and-deployment.md
- docs/octoacme-retrospective-and-continuous-improvement.md
- docs/octoacme-roles-and-personas.md

## How to use
- Browse these docs to find templates, checklists, and process guidance.
- Keep the One‑pager and project README in the project repo up to date; use the Risk Register and Retrospective action items to feed continuous improvements back into the backlog.
- If you'd like to propose changes to any document, use the "Add Content to Project Management Process Docs" issue template under .github/ISSUE_TEMPLATE/.
