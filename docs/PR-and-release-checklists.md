# PR & Release Checklists (Process Improvements)

This file contains pragmatic checklists to reduce friction and ambiguity in common handoffs: PR reviews, release readiness, and deployments.

## Pull Request Checklist (use in PR description)
- [ ] Issue linked and acceptance criteria included
- [ ] Small, focused changes (prefer <= 400 lines)
- [ ] Unit tests added/updated for new logic
- [ ] Relevant integration tests included or test plan documented
- [ ] Linting and static analysis pass locally
- [ ] Performance/security impact noted if applicable
- [ ] Docs/README updated where process or user-facing behavior changed
- [ ] Reviewer(s) assigned (include Technical Lead / QA Lead when relevant)
- [ ] CI green: unit/integration tests and security scans

Example PR template snippet:
- Summary:
- Linked issue:
- Acceptance criteria:
- Testing notes:
- Rollout/observability considerations:
- Reviewer checklist: (Technical Lead, QA, Product)

## Release Readiness Checklist
Pre-release:
- [ ] All acceptance criteria met and verified in PRs
- [ ] CI and security scans passed for release commit(s)
- [ ] QA smoke tests passed in staging
- [ ] Release notes drafted and reviewed
- [ ] Rollback plan documented (who, how, timeline)
- [ ] Observability: dashboards/alerts configured or validated

Release:
- [ ] Deploy to staging then production via pipeline
- [ ] Run post-deploy smoke tests

Post-release:
- [ ] Monitor key metrics for an agreed period (e.g., X hours/days)
- [ ] Capture any incidents / RCA if degradation occurs
- [ ] Update risk register or retrospective action items as needed

## When to involve new personas
- Technical Lead: major architecture/design changes or cross-service integrations
- UX Designer: UI/UX acceptance criteria or usability testing items
- Data Analyst: feature success metrics, instrumentation, dashboards
- SRE/Release Engineer: changes touching deploy pipelines, infra, or runbooks
- QA Lead: release acceptance criteria, test coverage gaps

These checklists should be referenced from the project README and PR templates so teams can consistently follow them.
