## Document Status

Approved

Version: 1.0

Owner: CTO Office

Related Documents

- Database Design.md
- ER Diagram.md
- Domain Model.md
- API Standards.md

---

# Purpose

Defines all entities, fields, enums, validation rules, and business constraints used throughout Habito.

This document is the source of truth for:

- Database
- Backend
- Mobile Apps
- Admin Portal
- Analytics

---

# Common Conventions

## UUID

All primary keys use:

```text
UUID v7
```

Reason:

- Sortable
- Distributed Friendly
- Better Index Locality

---

## Timestamp

Format:

```text
UTC

ISO-8601
```

Example:

```text
2026-01-15T10:30:00Z
```

---

# Customer

## customers

### id

Type:

UUID

Required:

Yes

Description:

Customer Identifier

---

### mobile_number

Type:

VARCHAR(20)

Required:

Yes

Unique:

Yes

Validation:

Indian Mobile Number

Example:

```text
+919876543210
```

---

### full_name

Type:

VARCHAR(200)

Required:

Yes

---

### email

Type:

VARCHAR(255)

Required:

No

Validation:

Email Format

---

### status

Type:

ENUM

Values:

```text
ACTIVE

SUSPENDED

DELETED
```

---

# Customer Address

## customer_addresses

### label

Type:

ENUM

Values:

```text
HOME

OFFICE

OTHER
```

---

### latitude

Type:

DECIMAL

Required:

Yes

---

### longitude

Type:

DECIMAL

Required:

Yes

---

# Worker

## workers

### status

Type:

ENUM

Values:

```text
ACTIVE

INACTIVE

SUSPENDED

TERMINATED
```

---

### category

Type:

ENUM

Values:

```text
ELECTRICIAN

PLUMBER

CARPENTER

HANDYMAN

CAR_WASH
```

---

### verification_status

Type:

ENUM

Values:

```text
PENDING

VERIFIED

REJECTED
```

---

### rating

Type:

DECIMAL(2,1)

Range:

```text
1.0 - 5.0
```

---

# Worker Availability

## worker_availability

### is_available

Type:

BOOLEAN

Purpose:

Dispatch Eligibility

---

# Pass

## passes

### status

Type:

ENUM

Values:

```text
ACTIVE

EXPIRED

CONSUMED

CANCELLED
```

---

### credits_total

Type:

INTEGER

Default:

3

---

### credits_remaining

Type:

INTEGER

Range:

```text
0 - 3
```

---

### expires_at

Type:

TIMESTAMP

Required:

Yes

---

# Credit Ledger

## credit_ledger

### transaction_type

Type:

ENUM

Values:

```text
CREDIT_GRANTED

CREDIT_CONSUMED

CREDIT_RESTORED
```

---

### credits

Type:

INTEGER

Must Be:

Positive

---

# Booking

## bookings

### category

Type:

ENUM

Values:

```text
ELECTRICIAN

PLUMBER

CARPENTER

HANDYMAN

CAR_WASH
```

---

### status

Type:

ENUM

Values:

```text
PENDING_ASSIGNMENT

ASSIGNED

WORKER_EN_ROUTE

WORKER_ARRIVED

IN_PROGRESS

COMPLETED

CANCELLED

NO_WORKER_AVAILABLE
```

---

### scheduled_at

Type:

TIMESTAMP

Required:

Yes

---

### completed_at

Type:

TIMESTAMP

Required:

No

---

# Booking Photos

## booking_photos

### photo_type

Type:

ENUM

Values:

```text
BEFORE

AFTER
```

---

### file_url

Type:

TEXT

Required:

Yes

---

# Ratings

## ratings

### rating

Type:

INTEGER

Range:

```text
1 - 5
```

---

### review

Type:

TEXT

Optional

---

# Payments

## payments

### provider

Type:

ENUM

Values:

```text
RAZORPAY
```

---

### amount

Type:

DECIMAL(10,2)

Currency:

INR

---

### status

Type:

ENUM

Values:

```text
CREATED

AUTHORIZED

CAPTURED

FAILED

REFUNDED
```

---

# Refunds

## refunds

### status

Type:

ENUM

Values:

```text
PENDING

APPROVED

PROCESSED

FAILED
```

---

# Support

## tickets

### status

Type:

ENUM

Values:

```text
OPEN

IN_PROGRESS

RESOLVED

CLOSED
```

---

### priority

Type:

ENUM

Values:

```text
LOW

MEDIUM

HIGH

CRITICAL
```

---

# Analytics

## analytics_events

### event_name

Type:

VARCHAR(100)

Required:

Yes

---

### payload

Type:

JSONB

Required:

Yes

---

# System

## outbox_events

### status

Type:

ENUM

Values:

```text
PENDING

PROCESSING

COMPLETED

FAILED
```

---

## audit_logs

### action

Type:

VARCHAR(100)

Required:

Yes

---

### metadata

Type:

JSONB

Optional

---

# Business Rules

## BR-001

A booking consumes exactly one credit.

---

## BR-002

Credits cannot become negative.

---

## BR-003

Only VERIFIED workers may receive assignments.

---

## BR-004

Only ACTIVE workers may receive assignments.

---

## BR-005

A completed booking may have only one rating.

---

## BR-006

Customer cannot have more than one ACTIVE pass simultaneously.

---

## BR-007

Booking must belong to exactly one customer.

---

# Outcome

Defines all entities, attributes, enums, validation rules, and business constraints used across Habito.