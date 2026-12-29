---
name: "AI JobApply Design System"
description: "Warm-neutral, high-throughput SaaS design system with terracotta primary, cerulean accent, and crisp 1px borders."
---

## Overview

AI JobApply is an automated job discovery, preference matching, and application operations platform built for job seekers and career operators who need clarity at scale. Inspired by Linear's crisp structural precision, Notion's calm content hierarchy, and Stripe's disciplined tabular data presentation, the interface prioritizes high information throughput without visual clutter.

The design style is **Compact Operational SaaS**: warm paper-like neutrals in light mode (`#FFF8F5` / `#FFFFFF`), deep charcoal neutrals in dark mode (`#161311` / `#1E1B19`), crisp 1px hairline borders, zero drop shadows on cards, and sharp 4px–6px corner radii. Terracotta (`#9B2F00` / `#C2410C`) anchors primary actions and active states, while cerulean (`#006399`) highlights analytical metrics and secondary links.

## Colors

The palette pairs a warm terracotta primary with a cool cerulean secondary over stone-warmed neutrals. Light and dark modes are calibrated independently for WCAG AA contrast.

- **Primary:** Terracotta (`#9B2F00` light, `#FFB59D` dark) drives primary CTAs, active navigation indicators, and automation triggers.
- **Secondary:** Cerulean (`#006399` light, `#94CCFF` dark) represents discovery metrics, platform distribution series, and informational links.
- **Surface Hierarchy:** Step outward from `surface` to `surface-container-lowest` (`#FFFFFF` in light mode) for elevated data cards, separated by `outline-variant` 1px borders.
- **Status Tokens:** Semantic `success`, `warning`, and `error` tokens are reserved strictly for application statuses (Applied, Shortlisted, Pending, Failed) and verification alerts.

```yaml
colors:
  light:
    primary: "#9B2F00"
    on-primary: "#FFFFFF"
    primary-container: "#C2410C"
    on-primary-container: "#FFECE7"
    secondary: "#006399"
    on-secondary: "#FFFFFF"
    secondary-container: "#7BC2FF"
    on-secondary-container: "#004F7B"
    tertiary: "#0051AF"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#0069DE"
    on-tertiary-container: "#ECF0FF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    success: "#15803D"
    on-success: "#FFFFFF"
    success-container: "#DCFCE7"
    on-success-container: "#14532D"
    warning: "#B45309"
    on-warning: "#FFFFFF"
    warning-container: "#FEF3C7"
    on-warning-container: "#78350F"
    background: "#FFF8F5"
    on-background: "#1E1B19"
    surface: "#FFF8F5"
    surface-dim: "#E0D8D5"
    surface-bright: "#FFF8F5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FAF2EE"
    surface-container: "#F4ECE8"
    surface-container-high: "#EEE7E3"
    surface-container-highest: "#E9E1DD"
    on-surface: "#1E1B19"
    surface-variant: "#FFDBD0"
    on-surface-variant: "#59413A"
    outline: "#8D7168"
    outline-variant: "#E1BFB5"
    inverse-surface: "#33302D"
    inverse-on-surface: "#F7EFEB"
    inverse-primary: "#FFB59D"
  dark:
    primary: "#FFB59D"
    on-primary: "#5D1800"
    primary-container: "#C2410C"
    on-primary-container: "#FFECE7"
    secondary: "#94CCFF"
    on-secondary: "#003352"
    secondary-container: "#0168A0"
    on-secondary-container: "#C9E3FF"
    tertiary: "#ADC6FF"
    on-tertiary: "#002E69"
    tertiary-container: "#0069DE"
    on-tertiary-container: "#ECF0FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    success: "#86EFAC"
    on-success: "#052E16"
    success-container: "#14532D"
    on-success-container: "#DCFCE7"
    warning: "#FCD34D"
    on-warning: "#451A03"
    warning-container: "#78350F"
    on-warning-container: "#FEF3C7"
    background: "#161311"
    on-background: "#E9E1DD"
    surface: "#161311"
    surface-dim: "#161311"
    surface-bright: "#3C3836"
    surface-container-lowest: "#100E0C"
    surface-container-low: "#1E1B19"
    surface-container: "#221F1D"
    surface-container-high: "#2D2927"
    surface-container-highest: "#383432"
    on-surface: "#E9E1DD"
    surface-variant: "#59413A"
    on-surface-variant: "#E1BFB5"
    outline: "#A88A81"
    outline-variant: "#59413A"
    inverse-surface: "#E9E1DD"
    inverse-on-surface: "#33302D"
    inverse-primary: "#AC3400"
```

## Typography

A three-role technical pairing: **Plus Jakarta Sans** provides geometric clarity for page titles and KPI figures, **Instrument Sans** delivers clean legibility for dense tables and form controls, and **Red Hat Mono** handles timestamps, job IDs, relevance scores, and tabular numbers.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.1px
  headline-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The application uses a **Persistent Sidebar + Fluid Main Canvas** layout on desktop (`1280px+`), with a 240px left navigation rail and a fluid main workspace padded at 20px (`page-margin`). On smaller viewports (`< 1024px`), the sidebar collapses into a toggleable drawer and multi-column KPI and chart grids stack into single columns.

A strict 4px base grid governs all spacing: `12px` (`gutter-md`) between bento cards and `16px` (`gutter-lg`) between major dashboard sections, supporting **CompactOps** density for scanning metrics and tables without crowding.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 24px
  page-margin: 20px
```

## Elevation & Depth

Hierarchy relies on **Low-Contrast Outlines and Tonal Surface Steps** rather than drop shadows. Cards sit on `surface-container-lowest` (`#FFFFFF` in light mode, `#100E0C` in dark mode) over the `surface` canvas, bounded by 1px `outline-variant` borders. Interactive rows and hover states shift smoothly to `surface-container-low` or `surface-container`. Shadows are omitted across cards and tables to preserve a crisp, flat engineering aesthetic.

## Shapes

The **CompactSharp** shape language keeps corners tight and purposeful: `6px` (`md`) for data cards and containers, `4px` (`sm`) for buttons, inputs, and badges, and `9999px` (`full`) reserved strictly for status indicator dots and user avatars.

```yaml
rounded:
  sm: 4px
  DEFAULT: 4px
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and immediate, matching the mechanical precision of an automation console. Interactive state changes (button hovers, row highlights, filter toggles) resolve in `100ms`, while drawers or theme transitions settle in `200ms`. No decorative looping animations are used; `prefers-reduced-motion` is respected.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, operational, and transparent. Copy states exact counts, statuses, and next actions without marketing fluff (e.g., *"3 applications paused for CAPTCHA verification"* rather than *"Oops! Something needs your attention"*).
- **Capitalisation:** Sentence case for all headings, labels, buttons, and table headers; Title Case for proper nouns (platform names like LinkedIn, Naukri, Indeed).
- **Terminology:** Use *Application* (not *Submission*), *Job Portal* (not *Board*), *Relevance Score* (0–100), and *Excel Tracker* (for the `.xlsx` workbook).
- **Button and action labels:** Action-oriented verb phrases (*Start Auto-Apply*, *Download Excel Tracker*, *Sync Portals*).
- **Numbers, dates, and units:** Tabular numerals (`tabular-nums`) for all KPIs, dates (`Dec 29, 2026`), percentages, and daily target ratios (`38 / 50`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
