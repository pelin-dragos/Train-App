# ADR-0004: Bootstrap Discovery-First Flow

## Status

Accepted

## Context

The seed startup flow was too execution-oriented at first contact. Users need a deterministic "discovery first" onboarding where AI pauses action and clarifies project intent before any setup or coding steps.

## Decision

Adopt a mandatory startup gate:

- user asks AI to read `docs/ai/CHAT_BOOTSTRAP_PROMPT.md`
- AI asks first "Ce proiect vrei sa construim?"
- AI runs a focused brainstorm
- AI proposes exactly 3 stack options
- AI waits for stack selection before any command execution, file edits, or implementation planning

## Consequences

- Better early alignment on product scope and constraints
- Less premature setup work and fewer wrong technology choices
- Slightly longer discovery phase before execution starts
