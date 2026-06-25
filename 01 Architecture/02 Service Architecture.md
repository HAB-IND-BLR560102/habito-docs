## Document Status

Approved

Version: 2.0

Owner: CTO Office

Related Documents

- [[01 System Architecture]]
- [[03 Security Architecture]]
- [[05 Dispatch Architecture]]
- [[01 Domain Model]]
- [[02 Event Catalog]]
- [[04 API Standards]]
---

# Purpose

Defines the logical backend architecture of Habito.

This document acts as the blueprint for:

- Go Code Structure
- Module Boundaries
- Ownership Rules
- Database Access Rules
- Event Publishing
- Future Service Extraction

---

# Architectural Style

Current:

Modular Monolith

Future:

Service-Oriented Architecture

---

# Why Modular Monolith

Benefits:

- Faster Development
- Easier Testing
- Lower AWS Cost
- Easier Debugging
- Reduced Operational Overhead

---

# Architecture Layers

```text
HTTP Layer

↓

Application Layer

↓

Domain Layer

↓

Repository Layer

↓

Database
```

---

# Layer Responsibilities

## HTTP Layer

Responsibilities:

- Request Parsing
- Authentication
- Authorization
- Validation
- Response Formatting

Contains:

- Handlers
- Middleware

Must Not:

- Contain Business Logic

---

## Application Layer

Responsibilities:

- Use Cases
- Orchestration
- Transactions
- Event Publishing

Contains:

- Services

Examples:

- Create Booking
- Purchase Pass
- Assign Worker

---

## Domain Layer

Responsibilities:

- Business Rules
- Domain Logic
- State Transitions

Contains:

- Entities
- Value Objects
- Domain Services

Examples:

- Booking Lifecycle
- Pass Lifecycle
- Dispatch Rules

---

## Repository Layer

Responsibilities:

- Database Access
- Query Execution
- Persistence

Contains:

- PostgreSQL Repositories
- Redis Repositories

Must Not:

- Contain Business Logic

---

# Backend Structure

```text
backend/

cmd/
└── api/

internal/

auth/
customer/
address/
worker/
pass/
booking/
dispatch/
payment/
notification/
support/
analytics/
admin/

shared/

eventbus/
cache/
middleware/
validator/
errors/
logger/
config/

pkg/

migrations/

scripts/
```

---

# Module Overview

## Auth Module

Responsibilities:

- OTP Generation
- OTP Verification
- JWT Creation
- Refresh Token Rotation
- Session Management

Owns:

- Sessions
- Tokens

Events:

- USER_LOGGED_IN
- USER_LOGGED_OUT

---

## Customer Module

Responsibilities:

- Customer Profile
- Customer Addresses
- Customer Status

Owns:

- Customers
- Addresses

Events:

- CUSTOMER_CREATED
- CUSTOMER_UPDATED

---

## Worker Module

Responsibilities:

- Worker Profile
- Skills
- Availability
- Verification

Owns:

- Workers
- Worker Documents
- Availability

Events:

- WORKER_CREATED
- WORKER_VERIFIED
- WORKER_SUSPENDED

---

## Pass Module

Responsibilities:

- Pass Purchase
- Pass Activation
- Credit Management
- Credit Restoration

Owns:

- Passes
- Credit Ledger

Events:

- PASS_PURCHASED
- PASS_ACTIVATED
- CREDIT_CONSUMED

---

## Booking Module

Responsibilities:

- Booking Creation
- Booking Lifecycle
- Ratings
- Reviews

Owns:

- Bookings
- Ratings
- Reviews

Events:

- BOOKING_CREATED
- BOOKING_CANCELLED
- BOOKING_COMPLETED

---

## Dispatch Module

Responsibilities:

- Worker Search
- Worker Ranking
- Assignment
- Retry Logic

Owns:

- Dispatch Rules

Events:

- DISPATCH_REQUESTED
- WORKER_ASSIGNED
- WORKER_REJECTED

---

## Payment Module

Responsibilities:

- Razorpay Integration
- Payment Verification
- Refunds
- Reconciliation

Owns:

- Payments
- Refund Records

Events:

- PAYMENT_SUCCESS
- PAYMENT_FAILED
- REFUND_CREATED

---

## Notification Module

Responsibilities:

- Push Notifications
- SMS Notifications
- Template Management

Owns:

- Notification Records

Events:

- NOTIFICATION_SENT
- NOTIFICATION_FAILED

---

## Support Module

Responsibilities:

- Ticket Creation
- Ticket Assignment
- Escalation

Owns:

- Support Tickets

Events:

- TICKET_CREATED
- TICKET_CLOSED

---

## Analytics Module

Responsibilities:

- Event Storage
- KPI Aggregation
- Dashboard Queries

Owns:

- Analytics Events

Events:

- Analytics Only

---

## Admin Module

Responsibilities:

- Operations Dashboard
- Worker Management
- Manual Dispatch
- Finance Operations

Owns:

- Admin Workflows

Events:

- ADMIN_ACTION
- MANUAL_ASSIGNMENT

---

# Dependency Rules

Allowed:

```text
Booking
    ↓
Dispatch Interface

Booking
    ↓
Notification Interface

Pass
    ↓
Payment Interface
```

---

Not Allowed:

```text
Booking
    → Worker Repository

Payment
    → Booking Repository

Dispatch
    → Payment Repository
```

Modules communicate through interfaces only.

---

# Database Ownership

|Module|Tables Owned|
|---|---|
|Auth|sessions, refresh_tokens|
|Customer|customers, addresses|
|Worker|workers, worker_documents|
|Pass|passes, credit_ledger|
|Booking|bookings, ratings|
|Payment|payments, refunds|
|Support|tickets|
|Analytics|analytics_events|

---

# Event Architecture

## Event Publishing

All modules may publish events.

Events are immutable.

---

## Outbox Pattern

Events are first written to:

```text
outbox_events
```

within the same database transaction.

---

## Event Flow

```text
Business Transaction

↓

Database Commit

↓

Outbox Event

↓

Background Worker

↓

Consumers
```

Consumers:

- Notifications
- Analytics
- Audit Logs

---

# Transaction Boundaries

Rule:

One business operation = one transaction.

Examples:

Purchase Pass

Transaction:

- Payment Verification
- Pass Creation
- Credit Ledger Entry
- Outbox Event

Commit Together.

---

# Background Jobs

Worker Process Handles:

- Notification Delivery
- Outbox Processing
- Retry Jobs
- Scheduled Expiry Jobs
- Cleanup Tasks

---

# API Ownership

## Auth APIs

```text
/api/v1/auth/*
```

---

## Customer APIs

```text
/api/v1/customers/*
```

---

## Pass APIs

```text
/api/v1/passes/*
```

---

## Booking APIs

```text
/api/v1/bookings/*
```

---

## Worker APIs

```text
/api/v1/workers/*
```

---

# Future Service Extraction

Extract only when justified.

Recommended Order:

1. Notification Service
2. Payment Service
3. Worker Service
4. Dispatch Service
5. Booking Service

---

# Service Extraction Triggers

Extract when:

- Independent Scaling Needed
- Deployment Bottlenecks
- Team Ownership Issues
- Performance Constraints

Do Not Extract:

- For Resume Driven Development
- Premature Optimization
- Theoretical Scale

---

# Architecture Decisions

ADR-006

Layered Architecture

Status:

Accepted

---

ADR-007

Interface-Based Module Communication

Status:

Accepted

---

ADR-008

Outbox Pattern

Status:

Accepted

---

ADR-009

Service Extraction By Need

Status:

Accepted

---

# Outcome

Defines the logical backend architecture of Habito and serves as the foundation for Go code organization, module ownership, event processing, and future scalability.