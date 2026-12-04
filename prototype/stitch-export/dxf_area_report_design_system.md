---
name: "DXF Area Report"
description: "Minimal, technical light-theme design system for an engineering CAD area reporting tool with one primary blue accent, neutral greys, flat hairline borders, and zero gradients."
---

## Overview

DXF Area Report is a precision engineering utility for civil, architectural, and MEP engineers who need fast, transparent area takeoffs from AutoCAD DXF floor plans. The interface communicates rigor and honesty: it never hides assumptions, never silently repairs malformed geometry, and presents every counted and skipped entity with tabular clarity.

The visual direction is **Technical Minimalism** in a strict **light theme**: crisp white and neutral grey surfaces, 1px hairline borders instead of drop shadows, zero gradients, zero decorative emojis, and a single engineering-blue primary accent reserved for primary actions and active states.

## Colors

The palette pairs a single engineering-blue primary accent (`#0037B0` / `#1D4ED8`) with cool-neutral grey surfaces and high-contrast ink. Semantic error tokens (`#BA1A1A`) are reserved strictly for rejected files and structural error states.

```yaml
colors:
  light:
    primary: "#0037B0"
    on-primary: "#FFFFFF"
    primary-container: "#1D4ED8"
    on-primary-container: "#FFFFFF"
    secondary: "#4D5B94"
    on-secondary: "#FFFFFF"
    secondary-container: "#E8E7F3"
    on-secondary-container: "#1A1B23"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F7F8FA"
    on-background: "#1A1B23"
    surface: "#FFFFFF"
    surface-dim: "#E8EAEE"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F7F8FA"
    surface-container: "#F0F2F5"
    surface-container-high: "#E6E8ED"
    surface-container-highest: "#DCE0E6"
    on-surface: "#1A1B23"
    surface-variant: "#E6E8ED"
    on-surface-variant: "#434655"
    outline: "#747686"
    outline-variant: "#D0D4DC"
    inverse-surface: "#2E3039"
    inverse-on-surface: "#F0F0FB"
    inverse-primary: "#B7C4FF"
  dark:
    primary: "#B7C4FF"
    on-primary: "#002682"
    primary-container: "#1D4ED8"
    on-primary-container: "#CAD3FF"
    secondary: "#B7C4FF"
    on-secondary: "#1D2C63"
    secondary-container: "#35437B"
    on-secondary-container: "#A4B2F1"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#11131B"
    on-background: "#E2E1ED"
    surface: "#11131B"
    surface-dim: "#11131B"
    surface-bright: "#373942"
    surface-container-lowest: "#0C0E16"
    surface-container-low: "#1A1B23"
    surface-container: "#1E1F27"
    surface-container-high: "#282932"
    surface-container-highest: "#33343D"
    on-surface: "#E2E1ED"
    surface-variant: "#434655"
    on-surface-variant: "#C4C5D7"
    outline: "#8E90A0"
    outline-variant: "#434655"
    inverse-surface: "#E2E1ED"
    inverse-on-surface: "#2E3039"
    inverse-primary: "#2151DA"
```

## Typography

**Libre Franklin** anchors page titles and section headings with geometric authority. **Source Sans 3** handles body copy, notices, and table labels with high legibility at small sizes. **Source Code Pro** is used for DXF layer identifiers, `INSUNITS` codes, file names, file sizes, and tabular numeric area values (`tabular-nums`).

All icons use Google **Material Symbols Outlined** (stroke weight 400, no fill) as simple technical line icons. Emojis are never used.

```yaml
typography:
  headline-lg:
    fontFamily: "Libre Franklin"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Libre Franklin"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Libre Franklin"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Source Sans 3"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Source Sans 3"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Source Sans 3"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Source Sans 3"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop-first single-column utility layout centered within a `1040px` max-width container (`24px` page margins on desktop, `16px` on mobile) built on a strict `4px` / `8px` spacing scale. Every interactive control (buttons, file-picker triggers, expandable table row toggles, and action links) maintains a minimum `44px` touch target height on mobile and desktop.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is conveyed through **low-contrast 1px hairline outlines** (`outline-variant`) and subtle neutral surface steps (`background` `#F7F8FA` → `surface` `#FFFFFF` → `surface-container` `#F0F2F5`). Drop shadows, backdrop blurs, and gradients are strictly forbidden.

## Shapes

Restrained, technical corner radii keep containers crisp and architectural. Buttons, inputs, and alert bars use `6px` (`DEFAULT`); cards, drop zones, and data tables use `8px` (`md`).

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are immediate and utilitarian. Hover states and expandable table row disclosures use fast color and opacity shifts; nothing loops decoratively except the determinate or indeterminate reading progress bar during file parsing.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  row-expand:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Factual, concise, transparent. Never embellish, never guess, never hide limitations.
- **Capitalisation:** Sentence case for headings, notices, and buttons; exact uppercase CAD layer names (`ROOMS`, `ZONES`, `WALLS`) and DXF header variables (`INSUNITS`).
- **Numbers & Units:** Area figures use two decimal places (`84.60`, `150.00`, `0.00`) in `tabular-nums` monospace, or `n/a` when drawing units are absent.
- **Do's and Don'ts:**
  - Do use simple line icons (`Material Symbols Outlined`) and neutral grey structural borders.
  - Do ensure every interactive button and expandable trigger has at least a `44px` height (`min-h-[44px]`).
  - Do not use gradients, drop shadows, glassmorphism, or emojis anywhere in the UI.
  - Do not invent unrequested navigation chrome, sidebars, or marketing copy.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Banner** → `@components/banner.html` — `banner-info`, `banner-with-action`, `banner-dismissible`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Loading** → `@components/loading.html` — `loading-linear`, `loading-linear-2`, `loading-circular`, `loading-circular-2`, `loading-meter`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
