---
name: "PrintDesk POS"
description: "Crisp daylight-first POS design system for cyber cafe, print shop, and online service counter billing."
---

## Overview

PrintDesk POS is a fast, counter-ready billing system built for cyber cafe and digital service shop owners who process walk-in orders—Xerox, B&W and colour prints, passport photos, lamination, and online form services—alongside PC browsing time. **DARK MODE ONLY. There is no light theme.** The interface uses a **Deep Navy Glassmorphism** aesthetic: a `#07070F` navy-black base with a slowly breathing radial violet glow (`#7C3AED` / `#A855F7`), translucent glass panels with 20–24px corners and subtle violet borders, and crisp `#FFFFFF` / `#A1A1B5` typography.

## Colors

**DARK MODE ONLY.** The palette anchors on a deep navy-black base (`#07070F`) with translucent white-tinted glass panels (`4–6%` white over base), violet borders (`20–35%` opacity), and a vibrant `#7C3AED` → `#A855F7` violet-to-purple gradient for primary actions and active states.

- **Background / Base:** Deep navy-black `#07070F` with a soft breathing radial violet glow (`#7C3AED` at 18–28% opacity centered slightly above middle, plus `#A855F7` at ~12% in the lower corner).
- **Glass Surfaces:** Semi-transparent dark panels with 1px violet-tinted borders and 1px inner top highlight (`rgba(255,255,255,0.06)`). Nested panels are darker and flatter than their parent, never lighter.
- **Primary & Gradient:** `#7C3AED` primary violet paired with `#A855F7` gradient partner for primary CTAs, active category pills, and selected payment chips.
- **Text:** Primary `#FFFFFF`, secondary `#A1A1B5` (always >= 4.5:1 contrast against panels).

```yaml
colors:
  primary: "#7C3AED"
  on-primary: "#FFFFFF"
  primary-partner: "#A855F7"
  primary-container: "#5B21B6"
  on-primary-container: "#EDE9FE"
  secondary: "#A1A1B5"
  on-secondary: "#07070F"
  secondary-container: "#241942"
  on-secondary-container: "#E9D5FF"
  tertiary: "#A855F7"
  on-tertiary: "#171717"
  error: "#F87171"
  on-error: "#450A0A"
  error-container: "#7F1D1D"
  on-error-container: "#FEE2E2"
  success: "#34D399"
  on-success: "#022C22"
  background: "#07070F"
  on-background: "#FFFFFF"
  surface: "#07070F"
  surface-container-lowest: "#0B0B15"
  surface-container-low: "#0F0F1C"
  surface-container: "#141424"
  surface-container-high: "#1B1B2E"
  on-surface: "#FFFFFF"
  surface-variant: "#1E1A33"
  on-surface-variant: "#A1A1B5"
  outline: "#8A8AA6"
  outline-variant: "#3D2E6B"
```

## Typography

**Space Grotesk** anchors headings at 600–700 weight with tight `-0.02em` letter spacing. **Instrument Sans** handles service names, inputs, and action labels with high legibility. **Space Mono** is reserved for bill numbers, unit rates, and receipt line totals (`tabular-nums`).

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.72px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.56px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.48px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.4px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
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
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-lg:
    fontFamily: "Space Mono"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.2px
  mono-md:
    fontFamily: "Space Mono"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Space Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The desktop POS uses a **three-column counter flow** on a 1280px viewport: a compact left category rail, a central quick-tap service catalog grid with keyboard search, and a sticky right-hand glassmorphic live bill & payment dock. Spacing follows a strict 4px/8px grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 20px
```

## Elevation & Depth

Hierarchy relies on **glassmorphism**: semi-transparent dark panels (`rgba(255,255,255,0.05)`) over the `#07070F` base with `backdrop-filter: blur(16px)`, a `1px` violet border (`rgba(124,58,237,0.25)`), a `1px` inner top highlight (`rgba(255,255,255,0.06)`), and a soft violet-tinted outer shadow. Nested panels are darker and flatter (`#0B0B15` / `#0F0F1C`) than their parent, never lighter.

## Shapes

Panels and cards use generous `20px–24px` corners; primary buttons use `16px` corners with a violet-to-purple horizontal gradient and subtle violet glow; inputs and secondary controls use `12px`, and status/discount chips use `full` (`9999px`).

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

The ambient radial violet glow behind the main content breathes slowly over `12s` (`opacity: 0.65` to `1.0`). Interactive button presses and service tile taps respond in `80ms`; modals enter smoothly in `200ms`.

```yaml
motion:
  state-change:
    duration: 80ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 140ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Copy is direct, counter-ready, and free of fluff.
- **Tone:** Practical, brisk, and clear.
- **Capitalisation:** Title Case for service names and primary action buttons ("Print & Save Bill", "Add Custom Item"); Sentence case for helper notes and empty states.
- **Numbers & Currency:** Use `tabular-nums` on all prices, quantities, and bill totals; format currency consistently (e.g., `₹20.00`).
- **Action Labels:** Use verb-first labels ("Print Bill", "Clear Bill", "Apply Discount") rather than generic "Submit" or "OK".

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
