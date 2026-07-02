# Product Evolution Playbook (MVP -> Growth -> Scale)

Use this playbook to decide what to build now, what to postpone, and when to move to the next product phase.

## 1) Phase Definitions

### MVP

Goal:

- prove user value and problem-solution fit with minimum safe scope

Must include:

- 3-7 core capabilities with end-to-end user value
- security baseline from `docs/standards/SECURITY_REQUIREMENTS.md`
- minimum tests and quality gates from `docs/testing/*` and `docs/standards/QUALITY_GATES.md`
- basic observability (logs + critical metrics + at least one alert path)

Must avoid:

- broad platform abstraction with no immediate use
- "nice-to-have" features without direct value signal
- premature multi-region/multi-tenant complexity unless mandatory

### Growth

Goal:

- improve reliability, delivery speed, and conversion/retention impact

Must include:

- reliability hardening for top user flows
- performance and error-budget tracking for critical paths
- stronger automation: CI quality/security gates, release discipline, rollback drills
- feature lifecycle discipline (spec -> slice -> verify -> document)

### Scale

Goal:

- support higher load, team velocity, and operational resilience

Must include:

- clear module boundaries and ownership
- capacity planning and bottleneck tracking
- stricter operational controls (alerts, runbooks, incident learning loops)
- explicit deprecation/versioning strategy for APIs and contracts

## 2) Phase Promotion Gates

Do not move to the next phase unless all conditions below are true.

### MVP -> Growth gate

- core MVP outcomes are measured and stable for at least one release cycle
- top-priority risks are documented and mitigated
- release and rollback process is repeatable
- roadmap has explicit priorities beyond MVP experiments

### Growth -> Scale gate

- capacity/reliability constraints are visible in production signals
- architecture limits and refactor priorities are documented via ADRs
- operational burden justifies additional complexity
- team/process can sustain stricter governance without blocking delivery

## 3) Feature Selection Rules by Phase

### MVP feature selection

Prioritize:

1. direct user value
2. security and correctness for core flow
3. minimal path to measurable outcome

Reject for now:

- platform-only epics
- broad refactors not tied to immediate risk or value

### Growth feature selection

Prioritize:

1. retention and reliability improvements
2. bottleneck and operational pain reduction
3. maintainability that unlocks next roadmap items

### Scale feature selection

Prioritize:

1. systemic reliability and performance risks
2. org/product scaling blockers
3. controlled architectural evolution

## 4) When to Document vs Implement

Always document first when one of these is true:

- API contract changes
- data model or migrations change
- security model changes (auth/authz, sensitive data handling)
- architecture/module boundaries change
- release/rollback strategy changes

Implementation can start immediately (same iteration) only when:

- feature passes `GOVERNANCE/DEFINITION_OF_READY.md`
- acceptance criteria are explicit and testable
- risk/security notes exist
- test plan exists

## 5) Mandatory Artifacts per Feature

Before coding:

- feature scope + acceptance criteria
- test plan
- security note
- risk note

After coding, before closing:

- verification evidence (tests/gates)
- state updates in `docs/state/PROJECT_STATUS.md` and `docs/state/NEXT_ACTIONS.md`
- decision update in `docs/state/DECISION_LOG.md` if needed
- ADR update if architecture changed
