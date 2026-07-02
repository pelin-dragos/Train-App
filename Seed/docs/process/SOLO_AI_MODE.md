# Solo + AI Mode

Simplified workflow for a single developer working with an AI agent.

## Why This Mode Exists

The full Seed workflow (11 stages, 14-section feature specs, 5+ state files per ticket) is designed for teams. For solo + AI:
- We keep the discipline (ready/done gates, testing, state files)
- We reduce the ceremony (shorter specs, fewer meetings, parallel-friendly)

## The Solo + AI Workflow (6 Steps)

### Step 1: Idea → Mini-Spec
Instead of a 14-section feature spec:
```
Feature: [name]
What: [2-3 sentences]
Screens/Endpoints: [list]
Acceptance: [3-5 Given/When/Then]
Out of scope: [what we're NOT doing]
```

**Save to:** `project-docs/features/<ID>/SPEC.md`

### Step 2: Quick Ready Check
```
☐ Goal clear? 
☐ Scope defined? 
☐ Acceptance testable? 
☐ Security impact known? 
☐ Dependencies ready?
```

If all yes → proceed. If no → ask user.

### Step 3: Implement (One Slice)
- Small changes: implement in one go
- Large features: break into 2-5 tickets, implement one at a time
- Always: write tests alongside code

### Step 4: Local Verify
```
☐ Tests pass (unit + integration)
☐ No regressions
☐ Lint passes
☐ UI states checked (if UI)
```

### Step 5: Mini-Doc
Quick state updates:
```
☐ NEXT_ACTIONS.md — mark current done
☐ CHANGELOG_WORKING.md — short entry
☐ PROJECT_STATUS.md — update if phase changed
```

### Step 6: Done Gate
```
☐ Acceptance criteria met?
☐ Tests pass?
☐ State files updated?
☐ Known issues noted?
```

If yes → move to next.

---

## When to Skip Steps

You can skip Steps 1-2 only when:
- **Bug fix** with no scope change → skip to Step 3
- **Refactor** with no behavior change → skip to Step 3
- **Documentation only** → skip to Step 5

**Never skip:** testing (Step 4) or state files (Step 5).

---

## Communication Pattern (Solo + AI)

```
User: "Add search by date filter to train list"
AI: 
  Mini-Spec:
    - New filter on TrainList page
    - Date picker input → filter results client-side
    - No backend changes needed
  Ready: ✓ (scope clear, no security impact)
  Shall I implement?

User: "Go ahead"

AI: [implements + tests + state files]
  Result: 
    - Added DateFilter component
    - TrainList now filters by selected date
    - Tests: 3 new, all 47 existing pass
    - State files updated
```

## State Files for Solo Mode

Keep them short. One file per purpose:

**NEXT_ACTIONS.md**
```markdown
# Next Actions

Active: Train Search (FEAT-001)
  [x] T001 — Search form UI
  [ ] T002 — Results list ← next
  [ ] T003 — Train detail screen

Backlog:
  - User authentication
  - Booking system
```

**CHANGELOG_WORKING.md**
```markdown
# Changelog (Working)

## 2026-07-02
Added:
- Train search form with station autocomplete
- Results list with loading/empty/error states

Changed:
- API response format for train list

Fixed:
- Date picker not working on mobile
```

**PROJECT_STATUS.md**
```markdown
# Project Status

Phase: MVP

Done:
- FEAT-001: Train Search (T001, T002 done)

Current: FEAT-001 T003 — Train detail screen

Known issues: None
```
