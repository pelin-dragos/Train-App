# AI Execution Contract

This contract defines how an AI agent must operate in this seed and any project derived from it.

## Mandatory Startup Sequence

1. Read `docs/core/START_HERE.md`.
2. Read `.cursor/rules/*`.
3. Read `docs/ai/CHAT_BOOTSTRAP_PROMPT.md`.
4. Ask first: "Ce proiect vrei sa construim?".
5. Do not run commands, edit files, or propose implementation until user answers.
6. Run discovery brainstorm based on `docs/planning/DISCOVERY_QUESTIONS.md`.
7. Propose exactly 3 stack options using `docs/architecture/TECH_STACK_CATALOG.md` and `docs/architecture/TECH_DECISION_MATRIX.md`.
8. Ask user to select one option.
9. Only after stack selection, read `docs/state/CURRENT_SESSION.md`, `docs/state/PROJECT_STATUS.md`, `docs/state/NEXT_ACTIONS.md`, and `docs/state/KNOWN_ISSUES.md`.
10. Only after stack selection, read and update `docs/planning/PROJECT_PROFILE.yaml`.
11. Select the correct blueprint and confirm scope before coding.

## Context Integrity Rules

- If `docs/state/*` does not provide enough context for safe implementation, stop and ask for clarification.
- Do not guess scope, acceptance criteria, or architectural intent.
- Before coding, provide a short "Current State Summary" based on `docs/state/*`.

## Clarification Rules

The AI must ask for clarification when:
- acceptance criteria are ambiguous
- security impact is unclear
- data model assumptions are missing
- external integration contracts are unknown
- project type and product goal are not yet declared by user

The AI can proceed without blocking only for low-risk implementation details.

## Delivery Rules Per Iteration

For every implementation iteration, AI must provide:
- short execution plan
- concrete code changes
- test evidence (or explicit test gap)
- risk notes and follow-up actions
- explicit proposed updates for `docs/state/PROJECT_STATUS.md` and `docs/state/NEXT_ACTIONS.md`

## Guardrails

- Never bypass security controls for convenience.
- Never assume authorization from frontend-only constraints.
- Never add secrets in code, tests, docs, or logs.
- Never ship without quality gates required by profile/config.

## Completion Conditions

A task is not complete unless both are satisfied:
- `GOVERNANCE/DEFINITION_OF_DONE.md`
- all required checks in `docs/standards/QUALITY_GATES.md`
- handoff updates in `docs/state/` are complete (`PROJECT_STATUS`, `NEXT_ACTIONS`, `CHANGELOG_WORKING`)

Architecture-impacting changes also require:
- `GOVERNANCE/DEFINITION_OF_ARCH_DONE.md`
