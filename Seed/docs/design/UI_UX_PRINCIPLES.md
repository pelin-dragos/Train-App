# UI/UX Principles

Core design philosophy for every project using this seed.

## 1. User-Centered Design
Every feature starts with:
- **Who is the user?** (role, technical level, context)
- **What is their goal?** (what they want to accomplish)
- **What is the context?** (mobile/desktop, online/offline, hurry/leisure)

## 2. The Design Ladder
```
Idea → Wireframe (text/sketch) → Approval → Mockup → Design Doc → Code
```
- Never skip a rung.
- The wireframe is the cheapest place to change direction.
- The mockup is the cheapest place to catch UX issues.

## 3. Mobile-First, But Not Mobile-Only
- Design for mobile first (constrained screen, touch input).
- Then expand to tablet and desktop.
- Content parity across devices.

## 4. Consistency Over Creativity
- Users should feel at home across all screens.
- Same button = same action everywhere.
- Same pattern = same behavior everywhere.
- Creativity belongs in solving user problems, not in inventing new UI patterns.

## 5. Don't Make Users Think
- Every screen should be self-explanatory in under 3 seconds.
- Remove unnecessary choices (Hick's Law).
- Label things clearly — no icons without text labels.

## 6. Forgiveness
- All destructive actions need confirmation ("Are you sure?")
- All forms must support undo or edit after submit.
- All errors must suggest the next action.

## 7. Speed is a Feature
- Show loading states within 200ms.
- If something takes >1s, show a progress indicator.
- If something takes >5s, show progress + estimated time + allow cancellation.
- Optimistic UI: show result immediately, update in background.

## 8. Accessibility is Not Optional
- Every screen must work with screen readers.
- Every action must be keyboard-accessible.
- Every color must pass WCAG contrast ratios.
- Every touch target must be large enough to tap.

## 9. Empty States Are Part of the Experience
- "No data" is not an error — it's an opportunity.
- Every empty state should: explain why it's empty + suggest what to do next.
- Never show a blank screen or a data table with 0 rows and no message.

## 10. User Testing Mindset
- Assume your design will be misunderstood on first try.
- Watch for: hesitation, wrong taps, confusion.
- Each iteration removes one source of confusion.
