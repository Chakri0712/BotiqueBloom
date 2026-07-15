---
name: BoutiqueBloom
description: Order management system for a boutique — warm, clean, mobile-first
colors:
  primary: "#6B4F3A"
  primary-light: "#8B7355"
  secondary: "#2D7D6F"
  secondary-light: "#E8F5F1"
  surface: "#FAFAF8"
  surface-raised: "#FFFFFF"
  neutral-50: "#F7F5F2"
  neutral-200: "#E5E2DD"
  neutral-400: "#A8A29E"
  neutral-600: "#6B6560"
  neutral-900: "#1C1917"
  error: "#DC2626"
  error-light: "#FEF2F2"
  warning: "#F59E0B"
  warning-light: "#FFFBEB"
  success: "#16A34A"
  success-light: "#F0FDF4"
typography:
  h1: { fontFamily: Inter, fontSize: 24px, fontWeight: 700, lineHeight: 1.2 }
  h2: { fontFamily: Inter, fontSize: 20px, fontWeight: 600, lineHeight: 1.3 }
  h3: { fontFamily: Inter, fontSize: 16px, fontWeight: 600, lineHeight: 1.4 }
  body-md: { fontFamily: Inter, fontSize: 14px, fontWeight: 400, lineHeight: 1.5 }
  body-sm: { fontFamily: Inter, fontSize: 12px, fontWeight: 400, lineHeight: 1.5 }
  label-md: { fontFamily: Inter, fontSize: 14px, fontWeight: 500, lineHeight: 1.4 }
  label-sm: { fontFamily: Inter, fontSize: 12px, fontWeight: 500, lineHeight: 1.4 }
rounded:
  sm: 6px
  md: 8px
  lg: 12px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "#FFFFFF"
    rounded: "{rounded.md}"
    padding: 12px 20px
    fontSize: 14px
    fontWeight: 600
  button-secondary:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.neutral-900}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    border: 1px solid {colors.neutral-200}
  input:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.neutral-900}"
    rounded: "{rounded.md}"
    padding: 10px 12px
    border: 1px solid {colors.neutral-200}
  card:
    backgroundColor: "{colors.surface-raised}"
    rounded: "{rounded.lg}"
    padding: 16px
    border: 1px solid {colors.neutral-200}
  badge-received:
    backgroundColor: "{colors.neutral-50}"
    textColor: "{colors.neutral-600}"
  badge-in-progress:
    backgroundColor: "{colors.warning-light}"
    textColor: "{colors.warning}"
  badge-ready:
    backgroundColor: "{colors.secondary-light}"
    textColor: "{colors.secondary}"
  badge-delivered:
    backgroundColor: "{colors.success-light}"
    textColor: "{colors.success}"
---

# BoutiqueBloom — Design

> Minimal design system for MVP. Warm, clean, mobile-first.

## Overview

BoutiqueBloom serves a boutique owner managing daily bag orders. The interface must feel:
- **Warm** — earthy tones that feel appropriate for a textile/clothing boutique
- **Clear** — information hierarchy is obvious at a glance
- **Fast** — large tap targets, minimal cognitive load, works on phone

The primary user is not tech-savvy. Every screen should be self-explanatory.

## Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `primary` | #6B4F3A | Buttons, active nav, brand accents — warm brown |
| `secondary` | #2D7D6F | Success states, positive indicators — teal |
| `surface` | #FAFAF8 | Page background — warm off-white |
| `surface-raised` | #FFFFFF | Cards, modals, inputs |
| `neutral-900` | #1C1917 | Primary text |
| `neutral-600` | #6B6560 | Secondary text |
| `neutral-400` | #A8A29E | Placeholder text |
| `neutral-200` | #E5E2DD | Borders, dividers |
| `error` | #DC2626 | Overdue orders, validation errors |
| `warning` | #F59E0B | In-progress status |
| `success` | #16A34A | Delivered, paid |

## Typography

Font: **Inter** (Google Fonts) — clean, highly legible at small sizes on mobile.

| Role | Size | Weight | Usage |
|------|------|--------|-------|
| h1 | 24px | 700 | Page titles |
| h2 | 20px | 600 | Section headings |
| h3 | 16px | 600 | Card titles |
| body-md | 14px | 400 | Default text |
| body-sm | 12px | 400 | Captions, metadata |
| label-md | 14px | 500 | Form labels, nav items |
| label-sm | 12px | 500 | Badges, tags |

## Layout

- **Mobile-first**: Design at 375px, scale up
- **Max content width**: 640px (centered on desktop)
- **Page padding**: 16px horizontal
- **Card gap**: 12px between cards in a list
- **Section gap**: 24px between page sections

## Components

### Status Badges

Map directly to `OrderStatus` enum:

| Status | Background | Text | Dot |
|--------|-----------|------|-----|
| Received | neutral-50 | neutral-600 | — |
| In Progress | warning-light | warning | ● amber |
| Ready | secondary-light | secondary | ● teal |
| Delivered | success-light | success | ● green |

### Payment Status

| Status | Display |
|--------|---------|
| Unpaid | Red text "Unpaid" |
| Partial | Warning badge "₹X / ₹Y" |
| Paid | Green text "Paid ✓" |

### Overdue Indicator

Orders past delivery date + not delivered → thin red left border (4px) on the order card.

## Do's and Don'ts

- ✅ Do use large tap targets (min 44px height for buttons)
- ✅ Do show loading states (skeleton, not spinner) for all data-fetching pages
- ✅ Do use the status badge colors consistently everywhere
- ✅ Do keep forms single-column on mobile
- ❌ Don't use more than 2 font weights on one screen
- ❌ Don't use the primary brown for text — only for interactive elements
- ❌ Don't add animations beyond simple transitions (keep it fast on 4G)
- ❌ Don't use icons without text labels (the owner may not understand icon-only UI)
