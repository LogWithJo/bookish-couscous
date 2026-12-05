---
name: "Index Card"
description: "Calm, tactile archival-stationery design system for Tasty Bites Restaurant using 1px borders, tonal surface separation, Newsreader headlines, and Instrument Sans UI copy."
---

## Overview

Index Card is a calm, tactile archival-stationery design system built for **Tasty Bites Restaurant**. It replaces noisy chrome and heavy drop shadows with crisp 1px borders, subtle tonal surface separation, generous whitespace, and clear typographic hierarchy. Every surface feels like a well-organized printed menu card and order ledger.

- **Aesthetic:** Tactile archival stationery with zero drop shadows (`shadow-md` and `shadow-lg` are forbidden).
- **Hierarchy:** Achieved through `1px` solid borders (`#D8DEE9` default, `#B5BFD1` hover/strong) and tonal stepping between `#F4F6FA` canvas, `#FFFFFF` cards, and `#E9EDF4` inset wells.
- **Voice:** Calm, direct, plain-spoken Sentence case copy with zero marketing fluff or ALL-CAPS shouting.

## Colors

The palette pairs a cool archival paper canvas (`#F4F6FA`) and crisp white card surfaces (`#FFFFFF`) with deep ink primary text (`#1A2133`) and a cobalt-indigo action accent (`#3249D6`). Warm amber (`#E5A91A`) highlights saved favorites and count badges, while semantic greens, ambers, and reds are reserved strictly for inline feedback and destructive confirmation states.

```yaml
colors:
  canvas: "#F4F6FA"
  surface: "#FFFFFF"
  surface-inset: "#E9EDF4"
  primary: "#3249D6"
  primary-hover: "#2639B3"
  on-primary: "#FFFFFF"
  accent: "#E5A91A"
  on-accent-text: "#7A5200"
  on-surface: "#1A2133"
  on-surface-muted: "#5A6479"
  border: "#D8DEE9"
  border-strong: "#B5BFD1"
  success: "#1E7F54"
  success-surface: "#E3F4EB"
  on-success: "#FFFFFF"
  warning: "#A86400"
  warning-surface: "#FBEFD9"
  error: "#C23A3A"
  error-surface: "#FBE7E7"
  on-error: "#FFFFFF"
```

## Typography

**Newsreader** brings editorial warmth to brand, section, and menu item headings. **Instrument Sans** handles all UI controls, prices, quantities, labels, and helper copy with crisp legibility and `tabular-nums` alignment for currency and counts.

```yaml
typography:
  headline-lg:
    fontFamily: "Newsreader"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: "Newsreader"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: "Newsreader"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.02em
  title-md:
    fontFamily: "Newsreader"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop (`1440px`) uses a centered max-width container with a 2/3 menu grid (3 columns on desktop, 4 columns on wide desktop) paired with a 1/3 sticky order summary panel below a sticky top header. Mobile (`390px`) collapses to a single-column flow with `16px` horizontal padding, `44px` minimum accessible touch targets, and a sticky bottom order bar. All spacing adheres strictly to the 8-step scale: `4, 8, 12, 16, 24, 32, 48, 64px`.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  3xl: 48px
  4xl: 64px
```

## Elevation & Depth

No box shadows are used on cards, panels, headers, or buttons (`shadow-md` and `shadow-lg` are strictly forbidden). Hierarchy is communicated solely through `1px` solid borders (`#D8DEE9` default, `#B5BFD1` on hover or strong emphasis) and tonal surface contrast (`#F4F6FA` canvas, `#FFFFFF` elevated cards, `#E9EDF4` inset quantity wells and input tracks). Modals sit over a `rgba(26,33,51,0.45)` scrim.

## Shapes

Corner radii step gently by container scale: `8px` for buttons, inputs, menu photos, and inline alert banners; `10px` for menu cards and the order summary panel; `16px` for confirmation modals; and `9999px` (pill) for item-count badges and status chips. Interactive controls use a `2px` solid `#3249D6` focus ring with `2px` offset.

```yaml
rounded:
  DEFAULT: 8px
  card: 10px
  modal: 16px
  full: 9999px
```

## Motion & Micro-interaction

Interactions respond crisply and quietly without bounce or decorative motion. Color and border transitions settle in `100ms`, while inline banners and modal overlays enter over `200ms` and exit in `150ms`. Always respect `prefers-reduced-motion`.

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

- **Tone:** Calm, direct, and plain-spoken. Never use marketing fluff, exclamation-heavy hype, or ALL-CAPS shouting.
- **Capitalization:** Sentence case across all headings, labels, buttons, and helper text (`Our menu`, `Your order`, `Add to cart`, `Process order`, `Clear cart`).
- **States & Feedback:** Replace blocking browser dialogs with in-context banners and a confirmation modal. Empty cart reads: *"Your cart is empty. Add items from the menu to start an order."* Invalid tax reads: *"Please enter a valid tax rate between 0 and 100."*
- **Numbers:** Display prices as whole or two-decimal currency (`$50`, `$12.00`) and entered tax percentages as entered (`Tax (12%)`), using `tabular-nums` everywhere.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Banner** → `@components/banner.html` — `banner-info`, `banner-with-action`, `banner-dismissible`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
