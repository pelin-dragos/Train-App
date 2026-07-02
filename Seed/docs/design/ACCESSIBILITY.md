# Accessibility Standards

Accessibility is not optional. These are minimum requirements.

## WCAG 2.1 Level AA Compliance

### Perceivable

| Requirement | How to implement |
|-------------|------------------|
| Text alternatives | All images have `alt` text, all icons have `aria-label` |
| Captions | Videos have captions or transcripts |
| Adaptable | Content makes sense when linearized (no layout-dependent reading order) |
| Distinguishable | Color is never the ONLY differentiator (add icons, text, patterns) |

### Operable

| Requirement | How to implement |
|-------------|------------------|
| Keyboard | All actions accessible via Tab + Enter/Space |
| No keyboard trap | Tab moves through all elements in logical order |
| Enough time | No auto-logout without warning, no time-limited actions without extension option |
| Seizures | No flashing content (>3 flashes per second) |
| Navigable | Skip links, headings hierarchy (h1→h2→h3), descriptive link text |

### Understandable

| Requirement | How to implement |
|-------------|------------------|
| Readable | Language attribute on `<html>` — `lang="ro"` for Romanian, `lang="en"` for English |
| Predictable | Same navigation on every page, consistent behavior |
| Input assistance | Error messages identify the field AND what went wrong |

### Robust

| Requirement | How to implement |
|-------------|------------------|
| Compatible | Valid HTML, ARIA attributes used correctly |

---

## Color Contrast Minimum

| Element | Ratio | Example |
|---------|-------|---------|
| Normal text (< 18px) | 4.5:1 | #1A1A2E on #FFFFFF ✅ |
| Large text (≥ 18px bold or ≥ 24px) | 3:1 | |
| UI components | 3:1 | Button borders, icons |

**Tool:** Use [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) or built-in browser DevTools.

---

## Touch Targets

| Platform | Minimum size |
|----------|-------------|
| Mobile | 44x44px |
| Desktop | 24x24px |
| Recommended | 48x48px for all |

---

## Screen Reader Support

```tsx
// Button with icon only
<button aria-label="Search trains">
  <SearchIcon />
</button>

// Live region for dynamic updates
<div aria-live="polite" aria-atomic="true">
  {notification}
</div>

// Error message linked to input
<input aria-describedby="email-error" id="email" />
<span id="email-error" role="alert">Please enter a valid email</span>
```

---

## Testing Accessibility

1. **Automated:** Run axe-core or Lighthouse a11y audit in CI
2. **Manual:** Tab through every page — can you reach every element?
3. **Screen reader:** Test with NVDA (Windows) or VoiceOver (Mac)
4. **Zoom:** Test at 200% zoom — no horizontal scroll, no content cut off
5. **Reduced motion:** Support `prefers-reduced-motion` — disable animations

---

## Checklist for Every Feature

- [ ] All images/icons have alt text or aria-label
- [ ] Keyboard navigation works end-to-end
- [ ] Color contrast ≥ 4.5:1 for text
- [ ] Touch targets ≥ 44x44px on mobile
- [ ] Error messages are associated with inputs
- [ ] No information conveyed solely by color
- [ ] Page has h1 heading
- [ ] Form labels are visible and associated
