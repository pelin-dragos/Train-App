# ADR-0005: Phase-Based Delivery Governance

## Status

Accepted

## Context

The seed already enforced linear slice execution, but phase progression (MVP to growth to scale) was not explicit enough for deterministic planning and feature selection.

## Decision

Adopt explicit phase-aware governance with:

- phase definitions and promotion gates in `docs/process/PRODUCT_EVOLUTION_PLAYBOOK.md`
- lifecycle review stage in `docs/process/MASTER_LIFECYCLE.md`
- phase-aware feature constraints and documentation-first triggers in `docs/standards/FEATURE_DEFINITION_STANDARD.md`

## Consequences

- Better control of scope and complexity during MVP
- Clearer transition criteria toward growth and scale
- More predictable decision logging and documentation cadence
