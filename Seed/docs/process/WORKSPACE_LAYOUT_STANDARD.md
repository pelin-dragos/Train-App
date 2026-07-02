# Workspace Layout Standard

Use this standard when starting a new project from this seed.

## Required Structure

```
<workspace-root>/
  .cursor/              # AI rules in root
  seed/                 # guidance pack (read-only by policy)
  app/                  # product code only
  project-docs/         # project-specific documentation only
```

## Rules

- `seed/` is guidance-only and should not be modified during product implementation.
- `app/` contains all source code, tests, and runtime assets.
- `project-docs/` contains project decisions, specs, plans, and operational notes.
- `.cursor/` must stay in workspace root so rules are always active.

## Manual Setup Steps

1. Create workspace root.
2. Create folders: `.cursor/`, `seed/`, `app/`, `project-docs/`.
3. Copy guidance assets into `seed/`.
4. Copy `.cursor/` into workspace root.
5. Scaffold code in `app/` from selected blueprint.
6. Initialize project documentation structure in `project-docs/`.

## Enforcement Guidance

- Never mix product code into `seed/`.
- Never treat `project-docs/` as optional; every feature must update it as required by standards.
- If a new chat starts, AI must recover context from project docs and seed guidance before coding.
