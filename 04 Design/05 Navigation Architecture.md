## Document Status

Approved

Version: 1.0

Owner: Product Team

Related Documents

- [[02 Customer App UX]]
- [[03 Worker App UX]]
- [[04 Admin Portal UX]]
- [[01 Design System]]

---

# Purpose

Defines navigation patterns across all Habito products.

This document serves as the source of truth for:

- Navigation Hierarchy
- Navigation Rules
- Deep Linking
- Screen Relationships
- User Flows

---

# Navigation Principles

## Principle 1

Users should always know where they are.

---

## Principle 2

Critical actions should be reachable within 2 taps.

---

## Principle 3

Primary navigation must remain consistent.

---

## Principle 4

Navigation should prioritize most frequent actions.

---

# Product Navigation Overview

Products:

```text
Customer App

Worker App

Admin Portal
```

---

# Customer App Navigation

Navigation Type:

Bottom Navigation

---

## Bottom Tabs

```text
Home

Bookings

Support

Profile
```

---

# Customer App Navigation Map

```text
Home
│
├── Pass Details
├── Book Service
│   ├── Category Selection
│   ├── Address Selection
│   ├── Schedule
│   ├── Review
│   └── Confirmation
│
└── Notification Center

Bookings
│
├── Upcoming
├── Completed
└── Booking Details

Support
│
├── Ticket List
├── Create Ticket
└── Ticket Details

Profile
│
├── Edit Profile
├── Address Management
├── Pass History
└── Settings
```

---

# Customer Navigation Rules

Home is default entry screen.

---

Booking Details accessible from:

- Home
- Bookings
- Notifications

---

Support accessible from:

- Bottom Navigation
- Booking Details

---

# Worker App Navigation

Navigation Type:

Bottom Navigation

---

## Bottom Tabs

```text
Jobs

Earnings

Profile
```

---

# Worker App Navigation Map

```text
Jobs
│
├── Assignment Offer
├── Assignment Details
├── Check In
├── Before Photos
├── Active Job
├── After Photos
└── Check Out

Earnings
│
├── Earnings Dashboard
└── Earnings History

Profile
│
├── Worker Profile
├── Documents
├── Availability
└── Settings
```

---

# Worker Navigation Rules

Jobs is default screen.

---

Assignment notifications open:

```text
Assignment Details
```

directly.

---

Check-In required before Active Job.

---

Check-Out blocked until:

- Before Photos Uploaded
- After Photos Uploaded

---

# Admin Portal Navigation

Navigation Type:

Sidebar Navigation

---

## Sidebar

```text
Dashboard

Bookings

Workers

Customers

Passes

Support

Payments

Analytics

Settings
```

---

# Admin Portal Navigation Map

```text
Dashboard
│
├── Booking Dashboard
├── Dispatch Dashboard
├── Revenue Dashboard
└── Support Dashboard

Bookings
│
├── Booking List
└── Booking Details

Workers
│
├── Worker List
├── Worker Profile
└── Verification

Customers
│
├── Customer List
└── Customer Profile

Passes
│
├── Pass Dashboard
└── Pass Details

Support
│
├── Ticket Queue
└── Ticket Details

Payments
│
├── Payment Dashboard
└── Refund Processing

Analytics
│
├── KPI Dashboard
└── Operational Reports

Settings
│
├── Users
├── Roles
└── Audit Logs
```

---

# Deep Linking

## Customer App

Supported:

```text
habito://booking/{booking_id}

habito://pass/{pass_id}

habito://ticket/{ticket_id}
```

---

## Worker App

Supported:

```text
habito-worker://assignment/{booking_id}

habito-worker://earnings
```

---

# Notification Navigation

## Customer

Booking Assigned

↓

Booking Details

---

Booking Completed

↓

Rating Screen

---

Ticket Updated

↓

Ticket Details

---

# Worker

Assignment Offered

↓

Assignment Details

---

Payment Processed

↓

Earnings Dashboard

---

# Back Navigation Rules

Customer App:

Back returns to previous screen.

---

Booking Success:

Back disabled.

Redirect:

Booking Details

---

Worker Check-Out Success:

Redirect:

Jobs Dashboard

---

# Authentication Navigation

Unauthenticated Users:

```text
Splash

↓

Login

↓

OTP

↓

Home
```

---

Authenticated Users:

```text
Splash

↓

Home
```

---

# Error Navigation

Network Failure:

Stay On Current Screen

Show Retry

---

Session Expired:

Redirect:

Login

---

# Future Navigation

Phase 2:

```text
Referral Program

Wallet

Membership Upgrades

Community Plans
```

---

# Navigation Decisions

NAV-001

Bottom Navigation For Mobile Apps

Status:

Accepted

---

NAV-002

Sidebar Navigation For Admin Portal

Status:

Accepted

---

NAV-003

Deep Link Support

Status:

Accepted

---

NAV-004

Home As Customer Default Screen

Status:

Accepted

---

NAV-005

Jobs As Worker Default Screen

Status:

Accepted

---

# Outcome

Defines the navigation architecture for Customer App, Worker App, and Admin Portal, ensuring consistent navigation, discoverability, and user experience across all Habito products.