# Design System

This document defines the visual language for the project.

## Design Tokens

### Colors

Define project-specific colors here when starting a new project:

```yaml
colors:
  primary: "#0066CC"     # Main actions, active states
  primary_dark: "#004C99"
  secondary: "#FF6B35"   # Highlights, CTAs
  background: "#FFFFFF"  # Page backgrounds
  surface: "#F5F7FA"     # Card backgrounds
  text_primary: "#1A1A2E"
  text_secondary: "#6B7280"
  border: "#E5E7EB"
  error: "#DC2626"
  success: "#16A34A"
  warning: "#F59E0B"
```

### Typography

```yaml
typography:
  font_family:
    sans: "Inter, system-ui, -apple-system, sans-serif"
    mono: "JetBrains Mono, Fira Code, monospace"
  scale:
    h1: "32px, bold, 1.2"
    h2: "24px, semibold, 1.3"
    h3: "18px, semibold, 1.4"
    body: "16px, regular, 1.5"
    body_small: "14px, regular, 1.5"
    caption: "12px, regular, 1.4"
```

### Spacing

```yaml
spacing:
  xxs: "4px"
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  xxl: "48px"
  xxxl: "64px"
```

### Border Radius

```yaml
radius:
  sm: "4px"
  md: "8px"
  lg: "12px"
  xl: "16px"
  full: "9999px"
```

### Shadows (Elevation)

```yaml
shadows:
  card: "0 1px 3px rgba(0,0,0,0.1)"
  dropdown: "0 4px 6px rgba(0,0,0,0.1)"
  modal: "0 10px 25px rgba(0,0,0,0.15)"
```

---

## Component Templates

### Button

| Variant | Use case | Style |
|---------|----------|-------|
| Primary | Main CTA | Solid primary bg, white text |
| Secondary | Alternative action | Outlined with primary border |
| Ghost | Low emphasis | No bg, text only |
| Danger | Destructive action | Red bg or red text |
| Disabled | Not available | Gray, not clickable |

States: default, hover, active, disabled, loading (spinner).

### Text Input

| State | What it looks like |
|-------|-------------------|
| Default | Border, label, placeholder text |
| Focus | Highlighted border (primary color) |
| Filled | User text visible |
| Error | Red border, error message below |
| Disabled | Gray bg, not interactive |
| Loading | Input is grayed + spinner |

### Card

| Purpose | Content standard |
|---------|-----------------|
| List item | Thumbnail/icon, title, subtitle, action |
| Detail | Full content with structured layout |
| Summary | Stat, label, trend indicator |

### Modal / Dialog

| Type | Use |
|------|-----|
| Alert | One action (OK), no escape |
| Confirmation | Two actions (Cancel + Confirm) |
| Form | Input fields + Submit |
| Bottom sheet | Options list / filter panel |

### Navigation

| Component | Mobile | Desktop |
|-----------|--------|---------|
| Bottom tab | ✅ Main navigation | ❌ |
| Sidebar | ❌ | ✅ Main navigation |
| Top bar | ✅ Title + actions | ✅ Title + actions |
| Breadcrumbs | ❌ | ✅ Current location |

---

## Implementation Rules

1. **Use tokens, not hardcoded values.** Never write `color: #0066CC` directly — use `--color-primary` or theme variable.
2. **Component library is the source of truth.** Every UI element is a component from this system.
3. **No one-off styling.** If a new style is needed, add it to the system, not to the component.
4. **Responsive by default.** All components adapt to screen size using the spacing scale.
