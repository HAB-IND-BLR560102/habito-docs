## Document Status

Draft

Version: 1.0

Owner: Operations Team

Related Documents

- [[ADR-005-Worker Supply Strategy]]
- [[ADR-006-Dispatch Strategy]]
- [[08 Booking Lifecycle]]
- [[Service Catalog]] 
- [[00 Glossary]]

---

# Purpose

Defines the complete lifecycle of a worker from onboarding to termination.

Serves as the source of truth for:

- Worker App
    
- Operations
    
- Dispatch Engine
    
- Finance
    
- Support
    
- Analytics
    

---

# Worker Overview

A Worker is a verified service professional authorized to fulfill Habito bookings.

MVP Categories:

- Electrician
    
- Plumber
    
- Carpenter
    
- Handyman
    
- Car Wash
    

---

# Worker State Machine

APPLIED

↓

DOCUMENT_PENDING

↓

VERIFICATION_PENDING

↓

TRAINING_PENDING

↓

PROBATION

↓

ACTIVE

---

Exception States

PAUSED

SUSPENDED

TERMINATED

---

# State Definitions

## APPLIED

Worker has submitted interest.

No verification performed.

---

## DOCUMENT_PENDING

Worker profile created.

Required documents missing.

---

Required:

- Aadhaar
    
- PAN
    
- Mobile Number
    
- Address Proof
    

---

## VERIFICATION_PENDING

Documents received.

Verification in progress.

Checks:

- Identity
    
- Address
    
- Background
    

---

## TRAINING_PENDING

Verification successful.

Training not completed.

---

## PROBATION

Worker approved.

Limited booking access.

Duration:

First 10 Completed Jobs

---

Requirements:

Rating ≥ 4.5

No serious complaints

---

## ACTIVE

Eligible for all dispatches.

Can receive bookings.

Can receive payouts.

---

## PAUSED

Temporary status.

Worker unavailable.

No dispatch participation.

---

## SUSPENDED

Worker temporarily blocked.

Requires review.

---

## TERMINATED

Worker permanently removed.

Cannot be reactivated.

---

# Worker Onboarding Journey

Application

↓

Document Upload

↓

Verification

↓

Training

↓

Probation

↓

Active

---

# Verification Requirements

Identity Verification

Required

---

Address Verification

Required

---

Background Verification

Required

---

Skill Verification

Required

---

# Training Requirements

Topics:

- Customer Etiquette
    
- Habito Standards
    
- GPS Check-In
    
- GPS Check-Out
    
- Photo Requirements
    
- Safety Guidelines
    
- Escalation Process
    

Training Completion Mandatory.

---

# Availability Lifecycle

Worker controls status.

Statuses:

AVAILABLE

ON_JOB

OFFLINE

PAUSED

---

Only AVAILABLE workers participate in dispatch.

---

# Booking Acceptance Lifecycle

Booking Offered

↓

Worker Receives Notification

↓

60 Second Response Window

---

Accept

↓

Booking Assigned

---

Reject

↓

Next Worker Selected

---

Timeout

↓

Next Worker Selected

---

# Service Execution Lifecycle

Worker Assigned

↓

Travel

↓

GPS Arrival

↓

Check-In

↓

Service

↓

Photo Upload

↓

Check-Out

↓

Booking Complete

---

# Earnings Lifecycle

Booking Completed

↓

Payout Generated

↓

Daily Settlement

↓

UPI Transfer

↓

Payout Completed

---

# Worker Performance Metrics

Tracked Continuously

---

Acceptance Rate

Target:

90%+

---

Completion Rate

Target:

95%+

---

Average Rating

Target:

4.5+

---

Cancellation Rate

Target:

Below 5%

---

No Show Rate

Target:

Below 2%

---

# Suspension Rules

Immediate Suspension

- Fraud
    
- Theft
    
- Safety Incident
    
- Fake GPS Activity
    
- Fake Photo Upload
    

---

Review Suspension

- Rating Below 4.0
    
- Repeated Complaints
    
- Excessive Cancellations
    

---

# Reactivation Rules

Operations Review Required.

Requirements:

- Investigation Complete
    
- Corrective Action Taken
    

---

# Termination Rules

Permanent Removal

Examples:

- Fraud
    
- Theft
    
- Criminal Activity
    
- Customer Safety Violation
    

---

# Notifications

Worker Accepted

Worker Rejected

Booking Assigned

Customer Cancelled

Payout Processed

Suspension Initiated

Reactivation Approved

---

# Analytics Events

WORKER_APPLIED

WORKER_VERIFIED

WORKER_TRAINED

WORKER_ACTIVATED

WORKER_ASSIGNED

WORKER_CHECKED_IN

WORKER_CHECKED_OUT

WORKER_PAUSED

WORKER_SUSPENDED

WORKER_TERMINATED

---

# Admin Actions

Operations Team can:

- Approve Worker
    
- Reject Worker
    
- Pause Worker
    
- Suspend Worker
    
- Reactivate Worker
    
- Terminate Worker
    

All actions audited.

---

# Success Metrics

Active Workers: 20+

Average Rating: 4.5+

Acceptance Rate: 90%+

Completion Rate: 95%+

---

# Outcome

Defines the complete lifecycle of a worker within the Habito marketplace and serves as the foundation for worker operations, payouts, and quality management.