## Document Status

Draft

Version: 1.0

Owner: Engineering Team

Related Documents

- [[01 Domain Model]]
- [[03 State Machines]]
- [[02 Event Catalog]]

---

# Purpose

Defines the API design standards for all Habito services.

These standards ensure:

- Consistency
- Scalability
- Maintainability
- Developer Experience

All APIs must follow this document.

---

# API Style

Architecture Style:

REST

Format:

JSON

Protocol:

HTTPS

Versioning:

URI Versioning

Example:

/api/v1/bookings

/api/v1/passes

/api/v1/workers

---

# Naming Conventions

Use plural resources.

Good:

GET /api/v1/bookings

GET /api/v1/workers

POST /api/v1/payments

Bad:

GET /api/v1/getBooking

POST /api/v1/createWorker

---

# HTTP Methods

## GET

Retrieve resources.

Example:

GET /api/v1/bookings/{id}

---

## POST

Create resources.

Example:

POST /api/v1/bookings

---

## PUT

Replace resource.

Example:

PUT /api/v1/customers/{id}

---

## PATCH

Partial update.

Example:

PATCH /api/v1/bookings/{id}

---

## DELETE

Soft delete only.

Example:

DELETE /api/v1/addresses/{id}

---

# Response Envelope

Every API response must follow:

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "error": null
}
```

---

# Success Response

Example:

```json
{
  "success": true,
  "data": {
    "bookingId": "bk_123"
  },
  "meta": {},
  "error": null
}
```

---

# Error Response

Example:

```json
{
  "success": false,
  "data": null,
  "meta": {},
  "error": {
    "code": "BOOKING_NOT_FOUND",
    "message": "Booking does not exist"
  }
}
```

---

# Standard Error Codes

## Authentication

```text
UNAUTHORIZED
INVALID_OTP
TOKEN_EXPIRED
TOKEN_INVALID
```

---

## Authorization

```text
FORBIDDEN
INSUFFICIENT_PERMISSIONS
```

---

## Validation

```text
VALIDATION_FAILED
INVALID_REQUEST
INVALID_INPUT
```

---

## Booking

```text
BOOKING_NOT_FOUND
INVALID_BOOKING_STATE
NO_WORKER_AVAILABLE
```

---

## Pass

```text
PASS_NOT_FOUND
PASS_EXPIRED
NO_CREDITS_AVAILABLE
```

---

## Payment

```text
PAYMENT_FAILED
PAYMENT_NOT_FOUND
REFUND_FAILED
```

---

# Authentication Standard

Customer App:

JWT Access Token

---

Worker App:

JWT Access Token

---

Admin Portal:

JWT Access Token

Role Based Access Control

---

# Authorization Standard

Roles:

```text
CUSTOMER
WORKER
SUPPORT
OPERATIONS
FINANCE
ADMIN
SUPER_ADMIN
```

---

# Pagination Standard

Query Parameters:

```text
?page=1
&pageSize=20
```

---

Response:

```json
{
  "success": true,
  "data": [],
  "meta": {
    "page": 1,
    "pageSize": 20,
    "totalRecords": 200,
    "totalPages": 10
  }
}
```

---

# Sorting Standard

Example:

```text
?sortBy=createdAt
&sortOrder=desc
```

---

# Filtering Standard

Example:

```text
?status=ACTIVE

?category=PLUMBER

?workerId=123
```

---

# Date Standard

Format:

ISO-8601

Example:

```text
2026-06-22T10:30:00Z
```

---

# Idempotency

Required For:

- Payments
- Refunds
- Pass Purchases
- Booking Creation

Header:

```text
Idempotency-Key
```

Duplicate requests must not create duplicate resources.

---

# Request Tracing

Every request must contain:

```text
X-Request-ID
```

Generated at API Gateway level.

---

# Rate Limiting

Public APIs:

```text
100 requests/minute
```

OTP APIs:

```text
5 requests/hour/mobile
```

Admin APIs:

```text
300 requests/minute
```

---

# Audit Requirements

The following actions must be audited:

- Refunds
- Credit Restorations
- Worker Suspension
- Worker Reactivation
- Booking Cancellation
- Manual Assignment

---

# API Versioning Strategy

Current:

```text
/api/v1
```

Future:

```text
/api/v2
```

Breaking changes require new version.

---

# Deprecation Policy

Support previous version:

Minimum 6 months.

---

# Security Requirements

All APIs must:

- Use HTTPS
- Validate JWT
- Validate Input
- Sanitize Payloads
- Log Security Events

---

# Observability

Every API should emit:

- Request Count
- Error Count
- Latency
- Success Rate

---

# API Documentation

Source of Truth:

OpenAPI 3.1

Swagger UI generated automatically.

---

# Outcome

Defines the API standards that every Habito backend service must follow.