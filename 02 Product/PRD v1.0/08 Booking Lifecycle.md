## Document Status

Draft

Version: 1.0

Owner: Product Team

Related Documents

- [[06 Customer Journey]]
- [[07 Pass Lifecycle]]
- [[ADR-005-Worker Supply Strategy]]
- [[ADR-006-Dispatch Strategy]]
- [[00 Glossary]]

---

# Purpose

Defines the complete lifecycle of a booking from creation to closure.

This document acts as the operational source of truth for:

- Customer App
- Worker App
- Dispatch Engine
- Admin Portal
- Support
- Analytics
- Finance
---

# Booking Overview

A booking represents a customer's request for a service.

A booking consumes:

1 Credit

only after successful service completion.

---

# Booking State Machine

DRAFT

↓

CREATED

↓

PENDING_ASSIGNMENT

↓

ASSIGNED

↓

WORKER_EN_ROUTE

↓

WORKER_ARRIVED

↓

IN_PROGRESS

↓

COMPLETED

↓

CLOSED

---

Exception States

CANCELLED

NO_WORKER_AVAILABLE

WORKER_NO_SHOW

FAILED

REFUNDED

REVISIT_REQUIRED

---

# State Definitions

## DRAFT

Booking flow started.

Not yet submitted.

No worker assignment initiated.

---

## CREATED

Customer confirmed booking.

Booking ID generated.

No worker assigned yet.

---

## PENDING_ASSIGNMENT

Dispatch engine searching for worker.

---

## ASSIGNED

Worker accepted booking.

Worker details shared with customer.

---

## WORKER_EN_ROUTE

Worker started travelling.

ETA available.

---

## WORKER_ARRIVED

Worker reached customer location.

GPS validation successful.

---

## IN_PROGRESS

Worker checked in.

Service execution started.

---

## COMPLETED

Worker completed service.

Required evidence submitted.

Awaiting customer feedback.

---

## CLOSED

Booking finalized.

No further actions required.

---

# Booking Creation Flow

Customer selects:

- Category
- Service
- Address
- Slot

↓

Confirm Booking

↓

Booking Created

↓

Status = CREATED

↓

Dispatch Triggered

↓

Status = PENDING_ASSIGNMENT

---

# Validation Rules

Before booking creation:

Verify:

- Customer Logged In
- Active Pass Available
- Available Credits > 0
- Category Eligible
- Address Present

If validation fails:

Booking creation blocked.

---

# Assignment Flow

Status:

PENDING_ASSIGNMENT

↓

Dispatch Engine identifies workers.

↓

Worker receives request.

↓

60 Seconds response window.

---

## Worker Accepts

Status:

ASSIGNED

Customer notified.

---

## Worker Rejects

Next worker selected.

---

## Timeout

Next worker selected.

---

## Five Consecutive Failures

Status:

NO_WORKER_AVAILABLE

Customer notified.

Credit preserved.

Support alert generated.

---

# Worker Arrival Flow

ASSIGNED

↓

Worker Starts Navigation

↓

WORKER_EN_ROUTE

↓

Worker Arrives

↓

GPS Validation

↓

WORKER_ARRIVED

---

# Service Execution Flow

Worker Actions:

- GPS Check-In
- Before Photo
- Service Execution
- After Photo
- GPS Check-Out

↓

Status = IN_PROGRESS

↓

Status = COMPLETED

---

# Completion Validation

Booking cannot complete unless:

GPS Check-In Exists

AND

GPS Check-Out Exists

AND

Before Photo Exists

AND

After Photo Exists

---

# Credit Consumption Rules

Credit is NOT consumed when:

- Booking Created
- Worker Assigned
- Worker Arrives

---

Credit IS consumed when:

Status = COMPLETED

---

Credits Consumed:

1

---

# Cancellation Rules

## Customer Cancellation

Before Assignment:

Allowed

Credit Not Consumed

---

After Assignment:

Operations Review

Worker Compensation May Apply

---

## Worker Cancellation

After Acceptance

Immediate Re-dispatch

Worker Cancellation Recorded

---

## Operations Cancellation

Allowed in exceptional situations.

Credit preserved.

---

# No Worker Available Flow

Status:

NO_WORKER_AVAILABLE

Actions:

- Customer Notified
- Credit Preserved
- Support Alert Generated

Customer Options:

- Choose New Slot
- Retry Booking
- Contact Support

---

# Worker No Show Flow

Definition:

Worker fails to arrive within SLA.

Status:

WORKER_NO_SHOW

Actions:

- Credit Returned
- Re-dispatch Attempt
- Support Escalation

---

# Revisit Flow

Trigger:

- Quality Issue
- Incomplete Work
- Operations Approval

Status:

REVISIT_REQUIRED

Possible Outcomes:

- Free Revisit
- Credit Restoration
- Refund    

---

# Refund Flow

Trigger Examples:

- Duplicate Payment
- Approved Service Failure
- Exceptional Support Resolution

Status:

REFUNDED

---

# Notifications

## Booking Created

Immediate

---

## Worker Assigned

Immediate

---

## Worker En Route

Immediate

---

## Worker Arrived

Immediate

---

## Booking Completed

Immediate

---

## Credit Consumed

Immediate

---

## No Worker Available

Immediate

---

## Worker No Show

Immediate

---

# Admin Actions

Admin can:

- View Booking
- Reassign Worker
- Cancel Booking
- Trigger Revisit
- Restore Credit
- Initiate Refund

All actions logged.

---

# SLA Targets

Assignment SLA

≤ 5 Minutes

---

Arrival SLA

≤ 60 Minutes

(ASAP Bookings)

---

Support Response SLA

≤ 15 Minutes

---

# Analytics Events

BOOKING_CREATED

BOOKING_ASSIGNED

WORKER_EN_ROUTE

WORKER_ARRIVED

BOOKING_STARTED

BOOKING_COMPLETED

BOOKING_CLOSED

BOOKING_CANCELLED

NO_WORKER_AVAILABLE

WORKER_NO_SHOW

REVISIT_CREATED

REFUND_CREATED

---

# Edge Cases

## Customer Has Multiple Active Passes

Consume credit from:

Pass Expiring First

(FEFO Strategy)

First Expiry First Out

---

## Worker Uploads Invalid Photo

Completion blocked.

---

## GPS Validation Fails

Completion blocked.

---

## Customer Unreachable

Operations review required.

---

## Duplicate Booking

Flag for review.

---

# Success Metrics

Booking Success Rate > 95%

Assignment SLA Compliance > 95%

Arrival SLA Compliance > 90%

No Show Rate < 2%

Cancellation Rate < 5%

---

# Outcome

Defines the complete operational lifecycle of a Habito booking and serves as the core workflow specification for the platform.