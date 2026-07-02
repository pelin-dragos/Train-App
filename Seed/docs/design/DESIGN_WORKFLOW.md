# Design Workflow

The step-by-step process from idea to implementation.

## Phase 1: Discovery (User + AI)

**Input:** User request or feature idea

**Action in chat:**
- AI asks clarifying questions from `docs/planning/DISCOVERY_QUESTIONS.md`
- User describes the feature in natural language
- AI identifies: screens, user flow, primary action, edge cases

**Output:** Shared understanding of what needs to be built.

---

## Phase 2: Wireframe Brief (AI → User)

**Action in chat:**
AI presents a text wireframe like:

```
Feature: Search Trains
Screen 1: Search Form
  - "From" field (autocomplete station)
  - "To" field (autocomplete station)
  - "Date" picker (default: today)
  - "Search" button (primary CTA)
  States: loading suggestions, empty "no stations found"

Screen 2: Search Results
  - List of trains: time, duration, price, operator
  - Filter bar at top (time range, price range)
  - Sort by (departure, price, duration)
  States: loading skeleton, empty "no trains found", error "connection failed"

Screen 3: Train Detail
  - Route map (text-based stations)
  - Available seats by class
  - "Book" button
  States: loading, loaded, booking in progress
```

**Format:**
```
Feature: [name]
Screens: [N screens]
User Flow: [step by step]
States per screen:
  - Loading, Empty, Success, Error, Edge
Navigation: [entry point, exits]
Copy notes: [tone, language]
```

---

## Phase 3: User Approval

- User reviews wireframe and approves or suggests changes.
- **No code until approval.**
- Changes are incorporated into the wireframe and re-presented.

---

## Phase 4: Design Doc (AI → project-docs/)

Once approved, save to:
```
project-docs/features/<FEAT-ID>/DESIGN.md
```

Structure:
```markdown
# Design: Feature Name

## Screens
### Screen 1: [Name]
- Entry: [where user comes from]
- Layout: [description]
- States: [each state with description]
- Primary action: [what user does]
- Exit: [where user goes next]

### Screen 2: [Name]
...

## User Flow
1. [Step 1]
2. [Step 2]
...

## Design Decisions
- [Why this approach?]
- [Alternatives considered]
```

---

## Phase 5: Implementation

- Read design doc before writing code.
- Implement screens matching the wireframe.
- If something deviates from design → update design doc first.

---

## Phase 6: Verification

- Compare implementation against wireframe.
- Check: all states implemented? (loading, empty, error, edge)
- Check: copy/language matches? 
- Check: navigation works end-to-end?
