# State Machines

## Document Status

Draft

Version: 1.0

Owner: Engineering Team

Related Documents

- [[01 Domain Model]]
- [[02 Event Catalog]]
- [[08 Booking Lifecycle]]
- [[09 Worker Lifecycle]]
- [[07 Pass Lifecycle]]

---

# Purpose

Defines all valid state transitions within Habito.

This document serves as the source of truth for:

- Backend Validation
- Business Logic
- APIs
- Database Constraints
- Event Generation
- Analytics

---

# Principles

A state transition must:

- Be deterministic
- Be auditable
- Generate an event
- Be reversible only through defined business rules

Invalid transitions must be rejected.

---

# Pass State Machine

## States

- PURCHASED
- ACTIVATED
- PARTIALLY_CONSUMED
- FULLY_CONSUMED
- EXPIRED

---

## Valid Transitions

```text
PURCHASED
├── ACTIVATED
└── EXPIRED

ACTIVATED
├── PARTIALLY_CONSUMED
└── EXPIRED

PARTIALLY_CONSUMED
├── PARTIALLY_CONSUMED
├── FULLY_CONSUMED
└── EXPIRED
```

---

## Invalid Examples

```text
FULLY_CONSUMED → ACTIVATED

EXPIRED → ACTIVATED

EXPIRED → PURCHASED
```

---

# Booking State Machine

## States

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

## Valid Flow

```text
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
```

---

## Failure Flows

```text
PENDING_ASSIGNMENT
↓
NO_WORKER_AVAILABLE
```

```text
ASSIGNED
↓
WORKER_NO_SHOW
```

```text
COMPLETED
↓
REVISIT_REQUIRED
```

```text
COMPLETED
↓
REFUNDED
```

---

## Cancellation Rules

```text
CREATED
↓
CANCELLED

PENDING_ASSIGNMENT
↓
CANCELLED

ASSIGNED
↓
CANCELLED
```

Operations approval required after assignment.

---

## Invalid Examples

```text
COMPLETED → ASSIGNED

CLOSED → IN_PROGRESS

REFUNDED → COMPLETED
```

---

# Worker State Machine

## States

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

## Valid Flow

```text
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
```

---

## Operational States

```text
ACTIVE
↓
PAUSED

PAUSED
↓
ACTIVE
```

---

## Enforcement States

```text
ACTIVE
↓
SUSPENDED

SUSPENDED
↓
ACTIVE

SUSPENDED
↓
TERMINATED
```

---

## Invalid Examples

```text
TERMINATED → ACTIVE

APPLIED → ACTIVE

DOCUMENT_PENDING → ACTIVE
```

---

# Worker Availability State Machine

## States

- AVAILABLE
- ON_JOB
- OFFLINE
- PAUSED

---

## Valid Flow

```text
OFFLINE
↓
AVAILABLE

AVAILABLE
↓
ON_JOB

ON_JOB
↓
AVAILABLE

AVAILABLE
↓
PAUSED

PAUSED
↓
AVAILABLE
```

---

## Invalid Examples

```text
OFFLINE → ON_JOB

PAUSED → ON_JOB
```

---

# Payment State Machine

## States

- PENDING
- SUCCESS
- FAILED
- REFUNDED

---

## Valid Flow

```text
PENDING
├── SUCCESS
└── FAILED
```

```text
SUCCESS
↓
REFUNDED
```

---

## Invalid Examples

```text
FAILED → SUCCESS

REFUNDED → SUCCESS
```

---

# Support Ticket State Machine

## States

- OPEN
- IN_PROGRESS
- ESCALATED
- RESOLVED
- CLOSED

---

## Valid Flow

```text
OPEN
↓
IN_PROGRESS
↓
RESOLVED
↓
CLOSED
```

---

## Escalation Flow

```text
OPEN
↓
ESCALATED

ESCALATED
↓
IN_PROGRESS
```

---

## Invalid Examples

```text
CLOSED → OPEN

RESOLVED → OPEN
```

---

# Notification State Machine

## States

- PENDING
- SENT
- FAILED

---

## Valid Flow

```text
PENDING
├── SENT
└── FAILED
```

---

# Event Requirements

Every state transition must generate:

- Event Name
- Previous State
- New State
- Timestamp
- Actor
- Entity ID

---

# Backend Enforcement

State transitions must be enforced at:

- API Layer
- Service Layer

Never rely solely on frontend validation.

---

# Audit Requirements

All state transitions must be recorded in:

Audit Log

Including:

- Entity
- Previous State
- New State
- Actor
- Timestamp

---

# Outcome

Defines all valid business state transitions within Habito and acts as the foundation for backend workflow enforcement.