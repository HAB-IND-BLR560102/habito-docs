## Document Status

Approved

Version: 1.0

Owner: Product Design

Related Documents

- [[01 Design System]]
- [[06 Design Tokens]]
- [[02 Customer App UX]]
- [[03 Worker App UX]]
- [[04 Admin Portal UX]]

---

# Purpose

Defines all reusable UI components used across Habito products.

This document serves as the source of truth for:

- Figma Components
- React Native Components
- React Web Components
- Design Consistency

---

# Component Principles

## Principle 1

Build Once

Use Everywhere

---

## Principle 2

Token Driven

No hardcoded colors or spacing.

---

## Principle 3

Accessibility First

Every component must support accessibility.

---

## Foundation Components

# Typography

## Text

Variants:

- H1
- H2
- H3
- Body
- Caption

Properties:

- Size
- Weight
- Color

---

# Icon

Library:

Lucide

Sizes:

- 16
- 20
- 24
- 32
- 48

---

# Divider

Variants:

- Horizontal
- Vertical

---

# Button Components

## Primary Button

Usage:

Primary Action

Examples:

- Buy Pass
- Book Service
- Confirm Booking

States:

- Default
- Loading
- Disabled
- Pressed

---

## Secondary Button

Usage:

Secondary Actions

Examples:

- Cancel
- Back
- Edit

---

## Tertiary Button

Usage:

Low Priority Actions

Examples:

- Learn More    
- View Details

---

## Danger Button

Usage:

Destructive Actions

Examples:

- Delete Address    
- Cancel Booking

---

## Icon Button

Usage:

Quick Actions

Examples:

- Edit
- Close
- Share

---

# Input Components

## Text Input

Types:

- Name
- Address
- Subject

States:

- Default
- Focus
- Error
- Disabled

---

## Mobile Input

Usage:

Authentication

---

## OTP Input

Length:

6 Digits

---

## Search Input

Usage:

Admin Portal Search

Future Global Search

---

## Text Area

Usage:

Support Tickets

Notes

Descriptions

---

# Feedback Components

## Toast

Variants:

- Success
- Error
- Warning
- Info

---

## Snackbar

Usage:

Temporary Actions

---

## Alert Banner

Variants:

- Success
- Warning
- Error
- Info

---

## Empty State

Properties:

- Illustration
- Title
- Description
- CTA

---

## Error State

Properties:

- Error Icon
- Message
- Retry CTA

---

## Success State

Properties:

- Success Icon
- Message
- CTA

---

# Card Components

## Pass Card

Displays:

- Plan Name
- Credits Remaining
- Expiry Date

Actions:

- Book Service

---

## Booking Card

Displays:

- Category
- Status
- Date

Actions:

- View Details

---

## Worker Card

Displays:

- Name
- Rating
- Category

---

## Payment Card

Displays:

- Amount
- Status
- Date

---

## Support Ticket Card

Displays:

- Ticket Number
- Status
- Priority

---

# Navigation Components

## Bottom Navigation

Customer App

Tabs:

- Home
- Bookings
- Support
- Profile

---

## Worker Bottom Navigation

Tabs:

- Jobs
- Earnings
- Profile

---

## Sidebar Navigation

Admin Portal

Sections:

- Dashboard
- Bookings
- Workers
- Customers
- Passes
- Support
- Payments
- Analytics
- Settings

---

## Top App Bar

Displays:

- Screen Title
- Actions

---

# Overlay Components

## Modal

Usage:

Critical Decisions

Examples:

- Cancel Booking
- Refund Confirmation

---

## Bottom Sheet

Usage:

Mobile Actions

Examples:

- Filters
- Confirmation

---

## Full Screen Dialog

Usage:

Complex Workflows

---

# Data Display Components

## Tag

Variants:

- Success    
- Warning
- Error
- Info
- Neutral

---

## Status Badge

Examples:

- Active
- Pending
- Cancelled
- Completed

---

## Timeline

Usage:

Booking Tracking

---

## List Item

Usage:

Notifications  
Settings  
History

---

## Table

Admin Portal Only

---

# Media Components

## Avatar

Variants:

- Customer
- Worker
- Admin

---

## Image Upload

Usage:

Before Photo  
After Photo  
Documents

---

## Image Gallery

Usage:

Booking Photos

---

# Business Components

## Credit Counter

Displays:

Remaining Credits

---

## Booking Status Tracker

Statuses:

```text
PENDING_ASSIGNMENT
ASSIGNED
WORKER_EN_ROUTE
WORKER_ARRIVED
IN_PROGRESS
COMPLETED
```

---

## Assignment Offer Card

Worker App

Displays:

- Category
- Distance
- Duration

Actions:

- Accept
- Reject

---

## Earnings Summary Card

Worker App

Displays:

- Daily Earnings
- Weekly Earnings
- Monthly Earnings

---

## KPI Card

Admin Portal

Displays:

- Revenue
- Active Workers
- Active Customers
- Bookings

---

# Loading Components

## Skeleton Loader

Usage:

Lists  
Cards  
Dashboard

---

## Shimmer Loader

Usage:

Content Placeholder

---

# Accessibility Requirements

All Components Must Support:

- Screen Readers
- Dynamic Text Scaling
- Minimum Touch Target 44px
- WCAG AA Contrast

---

# Component Naming Convention

Format:

```text
<Component><Variant>
```

Examples:

```text
PrimaryButton

BookingCard

PassCard

CreditCounter

StatusBadge
```

---

# Versioning

Component Changes Require:

- Design Review
- Product Review
- Engineering Review

---

# Future Components

Phase 2:

- Referral Card
- Coupon Card
- Wallet Card
- Community Plan Card

---

# Component Decisions

CL-001

Single Component Library

Status: Accepted

---

CL-002

Token Driven Components

Status: Accepted

---

CL-003

Accessibility First

Status: Accepted

---

# Outcome

Defines the complete Habito component library and serves as the implementation blueprint for Figma, React Native, React Web, and future design systems.