# START HERE

This is the first file both humans and AI agents should read.

## Mission

Create production-ready software projects with consistent standards, security controls,
delivery discipline, and a **design-first approach** covering UI/UX, testing, error handling,
debugging, and performance.

## First Steps

1. User says: "Citeste `docs/ai/CHAT_BOOTSTRAP_PROMPT.md`"
2. AI reads:
   - `.cursor/rules/00-core-principles.mdc`
   - `.cursor/rules/05-agent-obligations-always.mdc`
   - `.cursor/rules/11-design-before-code.mdc`
   - `docs/core/AI_EXECUTION_CONTRACT.md`
   - `docs/process/SOLO_AI_MODE.md` (for solo devs)
3. AI asks: "Ce proiect vrei sa construim?"
4. Brainstorm using `docs/planning/DISCOVERY_QUESTIONS.md`
5. AI proposes exactly 3 stack options using:
   - `docs/architecture/TECH_STACK_CATALOG.md`
   - `docs/architecture/TECH_DECISION_MATRIX.md`
6. User selects one option
7. Create workspace layout manually (`seed/`, `app/`, `project-docs/`)
8. Fill `docs/planning/PROJECT_PROFILE.yaml`
9. Select the correct blueprint from `BLUEPRINTS/`
10. For UI features: follow `docs/design/DESIGN_WORKFLOW.md` (wireframe → approve → code)
11. Initialize state files before coding
12. Follow `docs/process/SOLO_LINEAR_WORKFLOW.md` or `docs/process/SOLO_AI_MODE.md`
13. Use `docs/testing/TESTING_PRACTICES.md` for practical testing guidance
14. Apply `docs/operations/ERROR_HANDLING.md` for structured error handling
15. Track performance with `docs/operations/PERFORMANCE.md`
16. Debug systematically with `docs/operations/DEBUGGING.md`

## Non-Negotiables

- Security first and fail secure
- Design-first: wireframe before UI code
- All 6 UI states for every component
- Explicit, testable architecture decisions
- Quality gates before merge
- State files updated after every ticket
- No sensitive data in code or logs
