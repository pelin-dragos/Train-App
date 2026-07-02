# START HERE

This is the first file both humans and AI agents should read.

## Mission

Create production-ready software projects with consistent standards, security controls, and delivery discipline.

## First Steps

1. In chat, user says only: "Citeste `docs/ai/CHAT_BOOTSTRAP_PROMPT.md`".
2. AI asks first: "Ce proiect vrei sa construim?" and waits.
3. AI runs brainstorm using `docs/planning/DISCOVERY_QUESTIONS.md`.
4. AI proposes exactly 3 stack options using:
   - `docs/architecture/TECH_STACK_CATALOG.md`
   - `docs/architecture/TECH_DECISION_MATRIX.md`
5. User selects one option.
6. Create workspace layout manually (`seed/`, `app/`, `project-docs/`) and place `.cursor/` in workspace root.
7. Fill `seed/docs/planning/PROJECT_PROFILE.yaml` with selected stack and project-specific decisions.
8. Confirm project type (`web-app`, `mobile-app`, `desktop-app`, `backend-api`, `fullstack-saas`).
9. Initialize state files in `project-docs/state/` before coding.
10. Generate code skeleton in `app/` using `scripts/init-project.ps1` or manually copy from `BLUEPRINTS/*/skeleton`.
11. Enforce rules from `.cursor/rules/` and read `seed/docs/core/AI_EXECUTION_CONTRACT.md`.
12. Follow contract and migration workflow in `seed/docs/process/API_CONTRACT_WORKFLOW.md` and `seed/docs/standards/MIGRATION_POLICY.md`.
13. Define each feature using `seed/docs/standards/FEATURE_DEFINITION_STANDARD.md` and `seed/TEMPLATES/feature-spec-template.md`.
14. Follow documentation rules in `seed/docs/standards/DOCUMENTATION_STANDARD.md`.
15. Follow testing strategy from `seed/docs/testing/TEST_STRATEGY.md` and `seed/docs/testing/MINIMUM_TEST_SET.md`.
16. Apply observability and release standards from `seed/docs/operations/*` and `seed/docs/release/*`.
17. Follow `seed/PLAYBOOKS/01-project-bootstrap.md`, `seed/docs/planning/TASK_GENERATION_PLAYBOOK.md`, and `seed/docs/process/SOLO_LINEAR_WORKFLOW.md`.
18. Enforce handoff with `seed/docs/process/SESSION_HANDOFF_PROTOCOL.md`.
19. Track risks in `project-docs/operations/` and enforce `seed/docs/standards/QUALITY_GATES.md`.
20. Follow virtual department model in `seed/docs/team/DEPARTMENTS_VIRTUAL.md` and RACI in `seed/docs/team/RACI_SOLO_AI.md`.
21. Run seed health checks with `scripts/validate-seed.ps1` and `seed/docs/audit/SEED_AUDIT_CHECKLIST.md` after major updates.

## Non-Negotiables

- Security first and fail secure
- Explicit, testable architecture decisions
- No sensitive data in code or logs
- Quality gates before merge and release
