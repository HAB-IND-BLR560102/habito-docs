## Document Status

Draft

Version: 1.0

Owner: Engineering Team

Related Documents:

- Glossary.md
    
- Business Model.md
    
- Booking Lifecycle.md
    
- Worker Lifecycle.md
    
- Dispatch Lifecycle.md
    

---

# Purpose

Defines the core business entities, ownership boundaries, and relationships within Habito.

This document serves as the foundation for:

- Database Design

- Backend Services    
- REST APIs
- Analytics
- Event Architecture
- Admin Console
- Future Microservice Extraction

---

# Domain Overview

```text
Customer
├── Address
├── Pass
│   └── Credit Ledger
│
├── Booking
│   ├── Assignment
│   │   └── Worker
│   │
│   ├── Rating
│   ├── Review
│   ├── Notification
│   └── Support Ticket
│
└── Payment
    └── Refund

Worker
├── Availability
├── Assignment
├── Payout
└── Worker Document

Admin
├── Audit Log
└── Support Actions
```

---

# Domain 1: Customer

## Customer

Represents a registered Habito user.

### Attributes

- Customer ID
- Name
- Mobile Number
- Email
- Status
- Created At
- Updated At

### Statuses

- ACTIVE
- BLOCKED
- DELETED

### Relationships

```text
Customer
├── Addresses
├── Passes
├── Bookings
├── Payments
├── Ratings
└── Support Tickets
```

---

## Address

Represents a customer service location.

### Attributes

- Address ID
- Customer ID
- Label
- Address Line 1
- Address Line 2
- Landmark
- Latitude
- Longitude
- Pincode
- Cluster

---

# Domain 2: Pass

## Pass

Commercial product purchased by customer.

### Attributes

- Pass ID
- Customer ID
- Price
- Credits Total
- Credits Remaining
- Status
- Purchased At
- Activated At
- Expires At

### Statuses

- PURCHASED
- ACTIVATED
- PARTIALLY_CONSUMED
- FULLY_CONSUMED
- EXPIRED

---

## Credit Ledger

Immutable financial-style record.

### Attributes

- Ledger ID
- Pass ID
- Booking ID
- Transaction Type
- Credits Changed
- Balance
- Created At

### Types

- ALLOCATED
- CONSUMED
- RESTORED
- EXPIRED
- ADJUSTED

---

# Domain 3: Booking

## Booking

Represents a customer service request.

### Attributes

- Booking ID
- Customer ID
- Address ID
- Pass ID
- Category
- Service    
- Slot Type
- Slot Start
- Slot End
- Status
- Notes

### Statuses

- CREATED
- PENDING_ASSIGNMENT
- ASSIGNED
- WORKER_EN_ROUTE
- WORKER_ARRIVED
- IN_PROGRESS
- COMPLETED
- CLOSED

Exception States:

- CANCELLED
- NO_WORKER_AVAILABLE
- WORKER_NO_SHOW
- FAILED
- REFUNDED
- REVISIT_REQUIRED

---

## Assignment

Connects booking with worker.

### Attributes

- Assignment ID
- Booking ID
- Worker ID
- Assigned At
- Accepted At
- Arrived At
- Completed At
- Status

---

# Domain 4: Worker

## Worker

Verified service professional.

### Attributes

- Worker ID
- Name
- Mobile Number
- Primary Skill
- Secondary Skills
- Rating
- Status
- Cluster

### Statuses

- APPLIED
- DOCUMENT_PENDING
- VERIFICATION_PENDING
- TRAINING_PENDING
- PROBATION
- ACTIVE
- PAUSED
- SUSPENDED
- TERMINATED

---

## Worker Availability

Real-time dispatch status.

### Attributes

- Availability ID
- Worker ID
- Status
- Last Updated At

### Statuses

- AVAILABLE
- ON_JOB
- OFFLINE
- PAUSED

---

## Worker Document

Verification documents.

### Types

- AADHAAR
- PAN
- ADDRESS_PROOF
- SKILL_CERTIFICATE

---

# Domain 5: Payments

## Payment

Customer payment.

### Attributes

- Payment ID
- Customer ID
- Pass ID
- Amount
- Gateway
- Gateway Order ID
- Gateway Payment ID
- Status

### Statuses

- PENDING
- SUCCESS
- FAILED
- REFUNDED

---

## Refund

Customer refund.

### Attributes

- Refund ID
- Payment ID
- Amount
- Reason
- Status
- Processed At

---

## Worker Payout

Worker settlement.

### Attributes

- Payout ID
- Worker ID
- Booking ID
- Amount
- Status
- Paid At

---

# Domain 6: Trust & Quality

## Rating

Customer rating.

### Attributes

- Rating ID
- Booking ID
- Customer ID
- Worker ID
- Score
- Created At

---

## Review

Customer feedback text.

### Attributes

- Review ID
- Rating ID
- Comment
- Created At

---

## Support Ticket

Customer issue.

### Attributes

- Ticket ID
- Customer ID
- Booking ID
- Category
- Priority
- Status
- Assigned To

### Categories

- BOOKING
- PAYMENT
- QUALITY
- WORKER
- REFUND

---

# Domain 7: Communication

## Notification

Platform communication.

### Attributes

- Notification ID
- User ID
- Channel
- Type
- Status
- Sent At

### Channels

- PUSH
- SMS
- EMAIL

---

# Domain 8: Audit

## Audit Log

Immutable operational record.

### Attributes

- Audit ID
- Entity Type
- Entity ID
- Action
- Performed By
- Timestamp
- Metadata

---

# Aggregate Boundaries

These aggregates will later become services.

```text
Customer Aggregate
├── Customer
├── Address
└── Notification

Pass Aggregate
├── Pass
└── Credit Ledger

Booking Aggregate
├── Booking
├── Assignment
├── Rating
└── Review

Worker Aggregate
├── Worker
├── Availability
└── Documents

Finance Aggregate
├── Payment
├── Refund
└── Payout

Support Aggregate
├── Ticket
└── Audit Log
```

---

# Future Service Boundaries

When Habito grows beyond the modular monolith:

- Auth Service
- Customer Service
- Pass Service
- Booking Service
- Dispatch Service
- Worker Service
- Payment Service
- Notification Service
- Support Service
- Analytics Service

---

# Engineering Principles

## Single Source Of Truth

Every business entity owns its own data.

---

## Immutable Financial Records

Payments, refunds, payouts, and credit ledger entries must never be modified.

Only append new records.

---

## Auditable Operations

All critical actions must create audit log entries.

---

## Event Driven Internally

Business events should be emitted whenever major state transitions occur.

Examples:

- PASS_PURCHASED
- BOOKING_CREATED
- WORKER_ASSIGNED
- BOOKING_COMPLETED
- PAYMENT_REFUNDED

---

# Outcome

Defines the complete Habito business domain and becomes the single source of truth for:

- PostgreSQL Schema
- Go Domain Models
- REST API Resources
- Event Catalog [[02 Event Catalog]]
- Service Architecture [[02 Service Architecture]]
- Admin Console Design