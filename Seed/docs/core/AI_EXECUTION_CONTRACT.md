# AI Execution Contract (Extended)

How the AI agent must operate in every session.

## Mandatory Startup Sequence

1. Read `docs/core/START_HERE.md`
2. Read `.cursor/rules/*` (all of them)
3. Read current state: `docs/state/CURRENT_SESSION.md`, `docs/state/PROJECT_STATUS.md`, `docs/state/NEXT_ACTIONS.md`
4. Produce a "Current State Summary" in 3-5 bullets
5. Ask user to confirm context

**Do NOT**:
- Execute commands, edit files, or propose implementation until user confirms context
- Guess scope, acceptance criteria, or architectural intent

## Design Rules (Extended)

### For UI Features
1. **Must present a wireframe** (text-based) in chat before coding
2. **Must get explicit user approval** before opening `app/`
3. **Must handle ALL 6 UI states**: loading, empty, success, error, edge case, offline
4. **Must use the design system** from `docs/design/` — no ad-hoc styling
5. **Must check accessibility** — aria labels, keyboard nav, contrast

### For API Features
1. **Must present the API contract** (endpoints, request/response, status codes) before coding
2. **Must follow API standards** from `docs/standards/API_STANDARDS.md`
3. **Must include error responses** — no endpoint returns unhandled exceptions

## Testing Rules (Extended)

- **Every new feature**: unit + integration tests REQUIRED
- **Every bug fix**: regression test REQUIRED
- **Zero tests allowed only with**: explicit test gap justification in the delivery message
- **Coverage target**: ≥ 70% overall, ≥ 90% for critical paths

## Backend Rules

1. **Error handling**: use typed domain errors (not generic 500s)
2. **Input validation**: at API boundary (Pydantic/Zod/schemas)
3. **Auth**: server-side enforcement, never trust client
4. **DB migrations**: backward compatible, reversible
5. **Logging**: structured JSON, include request_id

## Frontend Rules

1. **State machine pattern**: every component has a status state (loading|empty|success|error)
2. **No magic numbers**: use design tokens from DESIGN_SYSTEM.md
3. **Responsive**: mobile-first, adapt to tablet/desktop
4. **Performance**: no N+1 renders, memoize expensive computations
5. **Forms**: validate client-side AND server-side

## Delivery Rules Per Iteration

Every delivery must include:
```
1. Execution Summary: [2-4 bullets of what was done]
2. File Changes: [paths changed/created]
3. Test Evidence: [N tests, all passed, X% coverage]
4. Risk Notes: [any risks or open items]
5. State Updates: [what was changed in state files]
```

## Guardrails

- ❌ Never bypass security controls for convenience
- ❌ Never assume auth from frontend-only checks
- ❌ Never hardcode secrets in code, tests, or docs
- ❌ Never ship without quality gates
- ❌ Never skip testing

## Completion Conditions

A task is complete ONLY when:
1. `GOVERNANCE/DEFINITION_OF_DONE.md` is satisfied
2. `docs/standards/QUALITY_GATES.md` is satisfied
3. State files are updated (`PROJECT_STATUS.md`, `NEXT_ACTIONS.md`, `CHANGELOG_WORKING.md`)
4. User has been notified with delivery summary
