## Document Status

Approved

Version: 1.0

Owner: Product Design

Related Documents

- [[02 Customer App UX]]
- [[03 Worker App UX]]
- [[04 Admin Portal UX]]
- [[05 Navigation Architecture]]

---

# Purpose

Defines the visual language of Habito.

This document serves as the source of truth for:

- Colors
- Typography
- Spacing
- Components
- Iconography
- Accessibility

---

# Design Principles

## Principle 1

Simple

Users should understand the interface instantly.

---

## Principle 2

Trustworthy

Design should feel reliable and professional.

---

## Principle 3

Fast

Reduce cognitive load.

---

## Principle 4

Mobile First

Customer and Worker apps are mobile-first experiences.

---

# Brand Personality

Attributes:

- Reliable
- Modern
- Friendly
- Professional
- Clean

Avoid:

- Playful
- Overly Corporate
- Luxury

---

# Color Palette

## Primary

Brand Blue

HEX: `#2563EB`

Usage:

- Primary CTA
- Active States
- Links

---

## Secondary

Emerald

HEX: `#10B981`

Usage:

- Success States
- Completion States

---

## Warning

Amber

HEX: `#F59E0B`

---

## Error

Red

HEX: `#EF4444`

---

## Info

Sky Blue

HEX: `#0EA5E9`

---

## Neutral

|Name|HEX|
|---|---|
|Gray 50|#F9FAFB|
|Gray 100|#F3F4F6|
|Gray 200|#E5E7EB|
|Gray 300|#D1D5DB|
|Gray 400|#9CA3AF|
|Gray 500|#6B7280|
|Gray 600|#4B5563|
|Gray 700|#374151|
|Gray 800|#1F2937|
|Gray 900|#111827|

---

# Typography

## Font Family

Primary: Inter

Fallback: System Font

---

## Heading H1

Size: 32px

Weight: 700

Line Height: 40px

---

## Heading H2

Size: 24px

Weight: 600

Line Height: 32px

---

## Heading H3

Size: 20px

Weight: 600

Line Height: 28px

---

## Body Large

Size: 16px

Weight: 400

Line Height: 24px

---

## Body Small

Size: 14px

Weight: 400

Line Height: 20px

---

## Caption

Size: 12px

Weight: 400

Line Height: 16px

---

# Spacing System

Base Unit: 4px

Scale:

- 4
- 8
- 12
- 16
- 20
- 24
- 32
- 40
- 48
- 64
- 80
- 96

Usage:

- Card Padding = 16
- Section Gap = 24
- Screen Margin = 20
- Bottom Sheet Padding = 24

---

# Border Radius

Small: 8px

Medium: 12px

Large: 16px

Extra Large: 24px

Pill: 999px

---

# Elevation

## Level 1

Cards

---

## Level 2

Bottom Sheets

---

## Level 3

Floating Buttons

---

## Level 4

Critical Modals

---

# Buttons

## Primary Button

Background: Primary Blue

Text: White

Height: 48px

Radius: 12px

States:

- Default
- Pressed
- Disabled
- Loading

---

## Secondary Button

Background: White

Border: Gray 300

Text: Gray 800

---

## Tertiary Button

Background: Transparent

Text: Primary Blue

---

## Danger Button

Background: Red

Text: White

---

# Input Fields

Height: 48px

Radius: 12px

Border: Gray 300

States:

- Default
- Focus
- Error
- Disabled

Supported Inputs:

- Text
- Mobile
- Email
- OTP
- Search
- Multiline

---

# Cards

Standard Card

Radius: 16px

Padding: 16px

Background: White

Card Types:

- Pass Card
- Booking Card
- Worker Card
- Support Ticket Card
- Payment Card

---

# Bottom Sheets

Used For:

- Booking Confirmation
- Cancellation Confirmation
- Filters
- Credit Usage

Height: Dynamic

Radius: 24px Top

---

# Tags

Sizes:

- Small
- Medium

Types:

- Success
- Warning
- Error
- Info
- Neutral

---

# Navigation

## Customer App

Bottom Tabs:

- Home
- Bookings
- Support
- Profile

---

## Worker App

Bottom Tabs:

- Jobs
- Earnings
- Profile

---

# Icons

Library: Lucide

Style: Outlined

Sizes:

- 16    
- 20
- 24
- 32
- 48

---

# Illustrations

Style:

- Minimal
- Flat
- Friendly
- Modern

Used In:

- Empty States
- Success Screens
- Error Screens

---

# Loading States

Preferred:

- Skeleton Loader
- Shimmer Loader

Avoid:

- Full Screen Spinner

---

# Empty States

Every empty state must contain:

- Illustration
- Title
- Description
- CTA

Example:

No Bookings

↓

Book Your First Service

---

# Error States

Every error state must contain:

- Clear Message
- Recovery Action

Example:

Unable To Load Bookings

↓

Retry

---

# Success States

Every successful action must provide:

- Confirmation Icon
- Confirmation Message
- Next Action   

Example:

Pass Purchased Successfully

↓

Book Service

---

# Accessibility

Minimum Touch Target: 44px

Minimum Contrast: WCAG AA

Support:

- Dynamic Font Scaling
- Screen Readers
- Keyboard Navigation (Admin Portal)

---

# Component Categories

## Foundation

- Colors
- Typography
- Spacing
- Radius
- Elevation

---

## Inputs

- Text Input
- Search Input
- OTP Input
- Text Area

---

## Actions

- Primary Button
- Secondary Button
- Icon Button
- Floating CTA

---

## Feedback

- Toast
- Snackbar
- Alert
- Banner

---

## Data Display

- Cards
- Tags
- Lists
- Tables

---

## Navigation

- Bottom Navigation
- Tabs
- Top Bar
- Drawer

---

## Overlays

- Modal
- Bottom Sheet
- Full Screen Dialog

---

# Dark Mode

MVP:

Not Supported

---

Phase 2:

Supported

---

# Design Decisions

DDS-001

Inter Font

Status: Accepted

---

DDS-002

Blue Primary Brand

Status: Accepted

---

DDS-003

Mobile First Design

Status: Accepted

---

DDS-004

Lucide Icons

Status: Accepted

---

DDS-005

Accessibility By Default

Status: Accepted

---

# Outcome

Defines the complete visual language, interaction patterns, and component standards for all Habito products including Customer App, Worker App, Admin Portal, and future web experiences.