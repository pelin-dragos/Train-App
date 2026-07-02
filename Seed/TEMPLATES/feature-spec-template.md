# Feature Spec Template (Phase-Aware)

Use this template before implementation.  
Project phase must match `docs/planning/PROJECT_PROFILE.yaml` (`mvp`, `growth`, `scale`).

## 1) Feature Identity

- Name:
- Owner:
- Phase (`mvp` | `growth` | `scale`):
- Linked action in `docs/state/NEXT_ACTIONS.md`:

## 2) Context and Value

- Problem statement:
- Target user/persona:
- User impact:
- Business/technical value:
- Success metric (baseline -> target):

## 3) Scope Boundaries

- In scope:
- Out of scope (explicit non-goals):
- Dependencies:
- Assumptions:
- Constraints (deadline, budget, legal, compliance):

## 4) Functional Contract

- Inputs:
- Outputs:
- API impact (endpoints, schemas, versioning):
- Data model impact:
- External integrations impact:

## 5) Phase-Specific Rule Check

### If phase is `mvp`

- [ ] Direct user-visible value or critical risk reduction
- [ ] One vertical slice only
- [ ] No speculative abstraction unless it unblocks current slice

### If phase is `growth`

- [ ] Improves reliability/retention/conversion/delivery speed
- [ ] Includes measurable baseline and expected delta
- [ ] Includes migration or compatibility note where needed

### If phase is `scale`

- [ ] Complexity is justified by load/resilience/team velocity need
- [ ] Operational impact is explicit (capacity, alerts, runbook)
- [ ] Versioning/deprecation impact is documented

## 6) Security Notes

- Auth/authz impact:
- Input validation and sanitization:
- Abuse/rate-limit considerations:
- Sensitive data handling impact:

## 7) Data and Migration

- Migration needed (yes/no):
- Migration plan:
- Rollback approach:
- Data integrity checks:

## 8) Testing Plan

- Unit tests:
- Integration tests:
- E2E tests:
- Security tests:
- Regression focus:
- Explicit test evidence required at close:

## 9) Observability and Ops

- Logs required:
- Metrics required:
- Alerts required:
- Incident/runbook impact:

## 10) Rollout and Release

- Rollout strategy (`direct` | `staged` | `feature flag`):
- Release notes impact:
- Rollback trigger and owner:

## 11) Documentation-First Triggers

If any item is "yes", documentation must be updated before coding starts:

- API contract change: yes/no
- DB schema/migration change: yes/no
- Auth/authz model change: yes/no
- Architecture/module boundary change: yes/no
- Release/rollback model change: yes/no

## 12) Documentation Updates

Before coding:

- [ ] Feature spec completed
- [ ] Ready criteria validated (`GOVERNANCE/DEFINITION_OF_READY.md`)
- [ ] Contract/migration docs updated (if applicable)

Before closing feature:

- [ ] `docs/state/PROJECT_STATUS.md`
- [ ] `docs/state/NEXT_ACTIONS.md`
- [ ] `docs/state/CHANGELOG_WORKING.md`
- [ ] `docs/state/DECISION_LOG.md` (if decisions changed)
- [ ] ADR updates (if architecture changed)
- [ ] Standards/docs updates (if required)

## 13) Acceptance Criteria (testable)

- [ ] Given/When/Then:
- [ ] Given/When/Then:
- [ ] Given/When/Then:

## 14) Done Gate

- [ ] `GOVERNANCE/DEFINITION_OF_DONE.md` satisfied
- [ ] `docs/standards/QUALITY_GATES.md` satisfied
