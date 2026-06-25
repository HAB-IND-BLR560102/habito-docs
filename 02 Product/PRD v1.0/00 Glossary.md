## Purpose

This document defines the official terminology used across Habito.

All Product, Engineering, Operations, Support, Analytics, Finance, and Design documentation must use these definitions.

---

# Customer

A registered user who purchases a Habito Pass and books services through the platform.

---

# Worker

A verified service professional onboarded to Habito who fulfills customer bookings.

Examples:

- Electrician
- Plumber
- Carpenter
- Handyman
- Car Wash Professional

---

# Pass

A prepaid service package purchased by a customer.

Current MVP Pass:

₹299

Includes:

- 3 Credits
- 30 Minutes Per Visit

---

# Credit

The unit of service consumption.

Rule:

1 Completed Visit = 1 Credit

---

# Visit

A service appointment between a customer and a worker.

A visit may contain multiple minor tasks completed within the included time window.

---

# Booking

A customer request for a service.

A booking progresses through predefined booking states until completion or cancellation.

---

# Assignment

The process of allocating a worker to a booking.

Managed by the Dispatch Engine.

---

# Dispatch

The system responsible for matching bookings with eligible workers.

Selection Criteria:

- Category Match
- Distance
- Availability
- Rating
- Acceptance Rate

---

# Slot

A customer-selected service window.

MVP Slots:

- ASAP
- 9 AM – 11 AM
- 11 AM – 1 PM
- 1 PM – 3 PM
- 3 PM – 5 PM
- 5 PM – 7 PM

---

# Cluster

A geographic operating zone.

MVP Cluster:

Whitefield

Workers and customers belong to clusters for dispatch optimization.

---

# ETA

Estimated Time of Arrival.

Displayed to customers after worker assignment.

---

# Revisit

A follow-up booking created due to:

- Quality Issue
- Incomplete Service
- Operations Approval

Revisits do not necessarily consume credits.

---

# Cancellation

Termination of a booking before successful completion.

Can be initiated by:

- Customer
- Worker
- Operations
- System

---

# No Show

A worker fails to arrive for an assigned booking within the expected SLA.

---

# Refund

Return of money to a customer.

Examples:

- Duplicate Payment
- Failed Payment Reconciliation
- Approved Service Failure

---

# Credit Restoration

Returning a previously consumed credit to a customer.

Examples:

- Worker No Show
- Quality Failure
- Operations Decision

---

# SLA

Service Level Agreement.

Examples:

- Assignment SLA = 5 Minutes
- Arrival SLA = 60 Minutes
- Support Response SLA = 15 Minutes

---

# Support Ticket

A customer issue requiring review by Support or Operations.

Examples:

- Worker Complaint
- Payment Issue
- Quality Concern

---

# Quality Audit

A review process used to verify service quality.

Includes:

- Photo Review
- GPS Verification
- Customer Follow-up

---

# Worker Rating

Average score assigned by customers.

Scale:

1 to 5

Used by the Dispatch Engine and Operations Team.

---

# Booking States

Official Booking States:

- DRAFT
- CREATED
- PENDING_ASSIGNMENT
- ASSIGNED
- WORKER_EN_ROUTE
- WORKER_ARRIVED
- IN_PROGRESS
- COMPLETED
- CLOSED
- CANCELLED
- NO_WORKER_AVAILABLE
- WORKER_NO_SHOW
- FAILED
- REFUNDED
- REVISIT_REQUIRED

Only these states may be used throughout the platform.

---

# Outcome

This document serves as the official vocabulary and terminology reference for Habito.