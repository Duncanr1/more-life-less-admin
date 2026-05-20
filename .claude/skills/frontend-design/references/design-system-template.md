# Design System Template

> Reference for Phase 2 extraction. Every design system produces exactly 3 files in `{app}/design-system/`.

## File 1: `tokens.css`

CSS custom properties organized by category. Single source of truth for all visual values.

```css
/* ============================================
   {DESIGN_NAME} Design Tokens
   Extracted from: {SOURCE_FILE}
   ============================================ */

/* -- Colors -- */
:root {
  --base: #____;           /* Page background */
  --card: #____;           /* Card / surface background */
  --ink: #____;            /* Primary text */
  --accent: #____;         /* Primary accent color */
  --accent-light: #____;   /* Accent hover / lighter variant */
  --border: #____;         /* Default border */
  --border-hover: #____;   /* Border on hover / focus */

  /* Status */
  --green: #____;
  --red: #____;
  --amber: #____;
}

/* -- Spacing Scale -- */
:root {
  --sp-1: 4px;  --sp-2: 8px;  --sp-3: 12px; --sp-4: 16px;
  --sp-5: 20px; --sp-6: 24px; --sp-8: 32px; --sp-10: 40px; --sp-12: 48px;
}

/* -- Radii -- */
:root {
  --radius-sm: 4px; --radius-md: 8px; --radius-lg: 12px; --radius-xl: 16px;
}

/* -- Typography -- */
:root {
  --font-display: '____', sans-serif;
  --font-body: '____', sans-serif;
  --font-mono: '____', monospace;

  --text-xs: 9px;   --text-sm: 10px;  --text-base: 12px; --text-md: 14px;
  --text-lg: 16px;  --text-xl: 20px;  --text-2xl: 24px;  --text-3xl: 28px;
  --text-4xl: 32px; --text-5xl: 48px;

  --weight-regular: 400; --weight-medium: 500;
  --weight-semibold: 600; --weight-bold: 700;

  --tracking-tight: -0.02em; --tracking-normal: 0;
  --tracking-wide: 0.04em; --tracking-wider: 0.12em; --tracking-widest: 0.18em;
}

/* -- Transitions -- */
:root {
  --ease-default: 0.15s ease;
  --ease-spring: 0.5s cubic-bezier(0.16, 1, 0.3, 1);
}
```

## File 2: `components.css`

Reusable component classes extracted from the prototype. Each class is self-contained.

```css
/* ============================================
   {DESIGN_NAME} Components
   Requires: tokens.css loaded first
   ============================================ */

/* List every reusable visual pattern as a class:
   .{name}-card      — Primary card/container
   .section-header   — Section title with decorative element
   .metric-number    — Large display numbers
   .mono-label       — Small uppercase labels
   .trend-up/down    — Status badges
   .btn-primary      — Primary button
   .btn-secondary    — Ghost button

   Include hover states, transitions, pseudo-elements, animation keyframes.
*/
```

## File 3: `DESIGN.md`

Human/AI-readable specification. Read this first, then use the CSS files.

```markdown
# {Design Name} — Design System

> Extracted from `{source_file}` on {date}

## Font Stack

| Role | Family | CDN |
|------|--------|-----|
| Display | {name} | `{cdn_url}` |
| Body | {name} | `{cdn_url}` |
| Mono | {name} | `{cdn_url}` |

## Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `--base` | #____ | Page background |
| `--card` | #____ | Card surfaces |

## Component Inventory

| Class | Description | Usage |
|-------|-------------|-------|
| `.{name}-card` | Primary card with border + hover | Metric cards, containers |

## Design Rules

### DO
- {Rule 1}

### DON'T
- {Rule 1}

## Iconography

{Icon library, default size, color tokens}
```

---

## Extraction Checklist

- [ ] Every CSS variable from the prototype's `:root` is in `tokens.css`
- [ ] Every repeated visual pattern has a class in `components.css`
- [ ] Font CDN URLs are documented in `DESIGN.md`
- [ ] Color palette table is complete
- [ ] Component inventory lists every class with a one-line description
- [ ] Do/Don't rules capture the design's distinctive constraints
- [ ] Animation keyframes included if the prototype uses entrance animations
