# Design Section Overview

This section covers the entire design process — from idea to UI implementation.

## Documents

| Document | What it covers |
|----------|----------------|
| `UI_UX_PRINCIPLES.md` | Core UX philosophy, design thinking approach, user-centered design |
| `DESIGN_WORKFLOW.md` | Step-by-step: wireframe → approve → design doc → implement |
| `DESIGN_SYSTEM.md` | Design tokens (colors, typography, spacing, shadows), component library |
| `COMPONENT_STATES.md` | Every UI state: loading, empty, error, success, edge cases |
| `ACCESSIBILITY.md` | a11y standards and testing |
| `NAVIGATION_AND_FLOWS.md` | Navigation patterns, user flows, screen maps |

## How to Use

1. **New project:** Read `UI_UX_PRINCIPLES.md` first, then create a design system from `DESIGN_SYSTEM.md`
2. **New feature:** Follow `DESIGN_WORKFLOW.md` — wireframe in chat, get approval, write design doc, code
3. **Every screen:** Apply `COMPONENT_STATES.md` — never ship a component without all states
4. **Navigation:** Design with `NAVIGATION_AND_FLOWS.md` before building routes

## Rule of Thumb
> If the user hasn't seen a wireframe, the code shouldn't exist yet.
