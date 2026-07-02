# ADR-0006: Split Workspace and Documentation Governance

## Status

Accepted

## Context

Projects derived from this seed need strict separation between immutable guidance assets, mutable product code, and project-specific documentation. Without explicit structure, guidance and implementation can drift or mix.

## Decision

Adopt a mandatory workspace split:

- `.cursor/` in workspace root
- `seed/` for guidance assets
- `app/` for product code
- `project-docs/` for project-specific documentation

Add explicit bootstrap command:

- manual workspace setup steps defined in `docs/process/WORKSPACE_LAYOUT_STANDARD.md`

Add documentation governance standard:

- `docs/standards/DOCUMENTATION_STANDARD.md`

## Consequences

- Better continuity across chats with deterministic artifact locations
- Cleaner boundaries between guidance, code, and project docs
- Stronger readiness checks before implementation starts
