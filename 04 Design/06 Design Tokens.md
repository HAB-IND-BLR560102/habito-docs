## Document Status

Approved

Version: 1.0

Owner: Product Design

Related Documents

- [[01 Design System]]
- [[08 Component Library]]
- [[02 Customer App UX]]
- [[03 Worker App UX]]

---

# Purpose

Defines all design tokens used across Habito products.

This document serves as the source of truth for:

- Colors
- Typography
- Spacing
- Radius
- Shadows
- Z-Index
- Motion

---

# Token Philosophy

Design decisions must never be hardcoded.

Use tokens everywhere.

---

# Color Tokens

## Primary

| Token | Preview | HEX |
|---------|---------|---------|
| Primary 50 | <span style="background:#EFF6FF;padding:0 20px;border-radius:4px;"> </span> | #EFF6FF |
| Primary 100 | <span style="background:#DBEAFE;padding:0 20px;border-radius:4px;"> </span> | #DBEAFE |
| Primary 500 | <span style="background:#2563EB;padding:0 20px;border-radius:4px;"> </span> | #2563EB |
| Primary 600 | <span style="background:#1D4ED8;padding:0 20px;border-radius:4px;"> </span> | #1D4ED8 |
| Primary 700 | <span style="background:#1E40AF;padding:0 20px;border-radius:4px;"> </span> | #1E40AF |

---

## Success

| Token | Preview | HEX |
|---------|---------|---------|
| Success 500 | <span style="background:#10B981;padding:0 20px;border-radius:4px;"> </span> | #10B981 |

---

## Warning

| Token | Preview | HEX |
|---------|---------|---------|
| Warning 500 | <span style="background:#F59E0B;padding:0 20px;border-radius:4px;"> </span> | #F59E0B |

---

## Error

| Token | Preview | HEX |
|---------|---------|---------|
| Error 500 | <span style="background:#EF4444;padding:0 20px;border-radius:4px;"> </span> | #EF4444 |

---

## Neutral

| Token | Preview | HEX |
|---------|---------|---------|
| Gray 50 | <span style="background:#F9FAFB;padding:0 20px;border-radius:4px;border:1px solid #ddd;"> </span> | #F9FAFB |
| Gray 100 | <span style="background:#F3F4F6;padding:0 20px;border-radius:4px;border:1px solid #ddd;"> </span> | #F3F4F6 |
| Gray 200 | <span style="background:#E5E7EB;padding:0 20px;border-radius:4px;"> </span> | #E5E7EB |
| Gray 300 | <span style="background:#D1D5DB;padding:0 20px;border-radius:4px;"> </span> | #D1D5DB |
| Gray 400 | <span style="background:#9CA3AF;padding:0 20px;border-radius:4px;"> </span> | #9CA3AF |
| Gray 500 | <span style="background:#6B7280;padding:0 20px;border-radius:4px;"> </span> | #6B7280 |
| Gray 600 | <span style="background:#4B5563;padding:0 20px;border-radius:4px;"> </span> | #4B5563 |
| Gray 700 | <span style="background:#374151;padding:0 20px;border-radius:4px;"> </span> | #374151 |
| Gray 800 | <span style="background:#1F2937;padding:0 20px;border-radius:4px;"> </span> | #1F2937 |
| Gray 900 | <span style="background:#111827;padding:0 20px;border-radius:4px;"> </span> | #111827 |
---

# Typography Tokens

## Font Family

```json
{
  "font.family.primary": "Inter"
}
```

---

## Font Sizes

```json
{
  "font.size.xs": "12px",
  "font.size.sm": "14px",
  "font.size.md": "16px",
  "font.size.lg": "20px",
  "font.size.xl": "24px",
  "font.size.2xl": "32px"
}
```

---

## Font Weights

```json
{
  "font.weight.regular": 400,
  "font.weight.medium": 500,
  "font.weight.semibold": 600,
  "font.weight.bold": 700
}
```

---

# Spacing Tokens

```json
{
  "space.1": "4px",
  "space.2": "8px",
  "space.3": "12px",
  "space.4": "16px",
  "space.5": "20px",
  "space.6": "24px",
  "space.8": "32px",
  "space.10": "40px",
  "space.12": "48px",
  "space.16": "64px"
}
```

---

# Radius Tokens

```json
{
  "radius.sm": "8px",
  "radius.md": "12px",
  "radius.lg": "16px",
  "radius.xl": "24px",
  "radius.full": "999px"
}
```

---

# Shadow Tokens

## Card

```json
{
  "shadow.card": "0px 1px 3px rgba(0,0,0,0.1)"
}
```

---

## Modal

```json
{
  "shadow.modal": "0px 10px 30px rgba(0,0,0,0.15)"
}
```

---

## Floating CTA

```json
{
  "shadow.fab": "0px 12px 40px rgba(0,0,0,0.20)"
}
```

---

# Size Tokens

## Button

```json
{
  "button.height": "48px"
}
```

---

## Input

```json
{
  "input.height": "48px"
}
```

---

## Touch Target

```json
{
  "touch.minimum": "44px"
}
```

---

# Icon Tokens

```json
{
  "icon.sm": "16px",
  "icon.md": "20px",
  "icon.lg": "24px",
  "icon.xl": "32px",
  "icon.2xl": "48px"
}
```

---

# Z Index Tokens

```json
{
  "z.base": 0,
  "z.dropdown": 100,
  "z.sticky": 200,
  "z.modal": 300,
  "z.toast": 400,
  "z.overlay": 500
}
```

---

# Motion Tokens

## Fast

```json
{
  "motion.fast": "150ms"
}
```

---

## Normal

```json
{
  "motion.normal": "250ms"
}
```

---

## Slow

```json
{
  "motion.slow": "400ms"
}
```

---

# Screen Tokens

```json
{
  "screen.mobile": "390px",
  "screen.tablet": "768px",
  "screen.desktop": "1280px"
}
```

---

# Platform Tokens

## Customer App

Theme:

Light

---

## Worker App

Theme:

Light

---

## Admin Portal

Theme:

Light

Desktop Optimized

---

# Accessibility Tokens

```json
{
  "contrast.minimum": "WCAG-AA",
  "touch.minimum": "44px"
}
```

---

# Token Governance

Changes require:

- Product Approval
- Design Approval
- Engineering Approval

---

# Design Decisions

DT-001

Token Based Design

Status: Accepted

---

DT-002

Single Source Of Truth

Status: Accepted

---

DT-003

Cross Platform Consistency

Status: Accepted

---

# Outcome

Defines all visual tokens used across Habito products and serves as the foundation for Figma, React Native, React Web, and future design systems.