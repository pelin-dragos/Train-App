# Documentation Standard

Use this standard for all project documentation in `project-docs/`.

## 1) Documentation Principles

- Documentation is implementation-critical, not optional.
- Write for execution: clear, testable, and action-oriented.
- Prefer one canonical source per topic; avoid conflicting duplicates.

## 2) Required Documentation Flow

Before coding a feature:

- Create or update feature spec in `project-docs/features/`.
- Document acceptance criteria and test plan.
- Document security and risk notes.
- Document API/data changes when applicable.

During implementation:

- Update status in `project-docs/state/`.
- Record notable decisions in `project-docs/decisions/`.

Before closing feature:

- Add verification evidence (tests/checks).
- Update next actions and known issues.
- Update rollout/rollback notes for release-impacting changes.

## 3) Mandatory Questions AI Must Ask

Before implementation starts:

- What user problem are we solving now?
- What is explicitly out of scope for this feature?
- What is the acceptance criteria?
- What security constraints apply?
- What is the rollback plan if this fails?

Before marking documentation as complete:

- Are all acceptance criteria testable?
- Are API/data/security impacts documented?
- Is there enough context for another developer or AI to continue without chat history?

## 4) Documentation Ready Gate (for implementation)

Documentation is ready for implementation only when all are true:

- Feature scope is explicit (in/out)
- Acceptance criteria are explicit and testable
- Test plan exists
- Security/risk notes exist
- Contract or migration notes exist when applicable

## 5) Documentation Done Gate (for handoff)

Documentation is done for a feature only when all are true:

- Verification evidence is recorded
- Current status is updated
- Next action is explicit
- Decision changes are logged
- No critical ambiguity remains for continuation
