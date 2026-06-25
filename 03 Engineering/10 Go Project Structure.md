## Document Status

Approved

Version: 1.0

Owner: CTO Office

Related Documents

- [[02 Service Architecture]]
- [[08 API Contracts]]
- [[05 Database Design]]
- [[09 Event Schemas]]
- [[03 Security Architecture]]

---

# Purpose

Defines the backend project structure for Habito.

This document serves as the source of truth for:

- Folder Structure
- Package Design
- Dependency Rules
- Coding Standards
- Testing Standards
- Configuration Management

---

# Architecture Style

Pattern:

```text
Modular Monolith

+

Clean Architecture

+

Domain Driven Design (Lightweight)
```

---

# Backend Repository Structure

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
logger/
errors/
config/

pkg/

migrations/

scripts/

deployments/

docs/

tests/
```

---

# Top Level Directories

## cmd

Purpose:

Application Entry Points

Example:

```text
cmd/api/main.go
```

---

Responsibilities:

- Bootstrap Application
- Dependency Injection
- Server Startup

---

## internal

Purpose:

Private Business Logic

Contains:

All Habito modules.

---

Rule:

Nothing outside backend may import internal.

---

## pkg

Purpose:

Reusable Utilities

Examples:

```text
uuid
time
pagination
crypto
```

---

## migrations

Purpose:

Database Migrations

Examples:

```text
001_create_customers.sql

002_create_workers.sql

003_create_bookings.sql
```

---

## deployments

Purpose:

Infrastructure Configuration

Examples:

```text
docker

terraform

ecs
```

---

## docs

Purpose:

Generated Documentation

Examples:

```text
swagger

openapi

architecture
```

---

# Module Structure

Every module follows identical structure.

Example:

```text
booking/

handler.go

service.go

repository.go

entity.go

dto.go

events.go

errors.go

routes.go

tests/
```

---

# Layer Structure

```text
HTTP Layer

↓

Service Layer

↓

Domain Layer

↓

Repository Layer

↓

Database
```

---

# Handler Layer

Responsibilities:

- Parse Requests
- Validate Input
- Invoke Service
- Return Response

Must Not:

- Access Database
- Contain Business Logic

---

Example:

```go
func CreateBooking(
    c *gin.Context,
)
```

---

# Service Layer

Responsibilities:

- Business Logic
- Transactions
- Event Publishing

Examples:

```text
Create Booking

Purchase Pass

Assign Worker
```

---

# Domain Layer

Contains:

- Entities
- Business Rules
- State Validation

Examples:

```text
Booking

Pass

Worker
```

---

# Repository Layer

Responsibilities:

- Database Queries
- Persistence
- Transactions

Must Not:

- Contain Business Logic
    

---

Example:

```go
type BookingRepository interface
```

---

# Shared Components

## Middleware

Location:

```text
shared/middleware
```

Examples:

```text
Authentication

Authorization

Rate Limiting

Request Logging

Request ID
```

---

## Validator

Location:

```text
shared/validator
```

Responsibilities:

- Request Validation
- Business Validation Helpers

---

## Logger

Location:

```text
shared/logger
```

Implementation:

Structured Logging

---

# Event Bus

Location:

```text
shared/eventbus
```

Purpose:

Internal Event Communication

---

Publish Example:

```go
eventBus.Publish(
    BookingCreatedEvent,
)
```

---

# Configuration Management

Location:

```text
shared/config
```

---

Sources:

```text
Environment Variables

AWS Secrets Manager
```

---

# Environment Structure

## Local

```text
.env.local
```

---

## Development

AWS Secrets Manager

---

## Staging

AWS Secrets Manager

---

## Production

AWS Secrets Manager

---

# Error Handling

Location:

```text
shared/errors
```

---

Pattern:

```go
type AppError struct
```

---

Example:

```text
BOOKING_NOT_FOUND

PAYMENT_FAILED

INVALID_OTP
```

---

# Logging Standards

Format:

JSON

---

Required Fields:

```text
timestamp

request_id

user_id

service

action

error
```

---

# API Routing

Location:

```text
routes.go
```

---

Example:

```text
/api/v1/auth

/api/v1/bookings

/api/v1/passes
```

---

# Dependency Rules

Allowed:

```text
Handler
    ↓
Service
    ↓
Repository
```

---

Not Allowed:

```text
Repository
    ↓
Handler

Service
    ↓
Handler
```

---

# Testing Strategy

## Unit Tests

Coverage Goal:

80%+

---

Test:

- Services
- Validators
- Domain Logic

---

## Integration Tests

Test:

- Repositories
- Database Queries
- Transactions

---

## API Tests

Test:

- Endpoints
- Authentication
- Authorization

---

# Testing Structure

```text
booking/

tests/

service_test.go

repository_test.go

handler_test.go
```

---

# Database Access

ORM:

None

---

Recommended:

```text
sqlc

+

pgx
```

Reason:

- Type Safe
- Fast
- Explicit Queries

---

Avoid:

```text
Heavy ORM
```

Examples:

- GORM
- Hibernate Style Abstractions

---

# Transactions

Rule:

Business operation = one transaction.

Example:

Purchase Pass

```text
Verify Payment

↓

Create Pass

↓

Create Ledger Entry

↓

Create Event

↓

Commit
```

---

# Code Standards

## Naming

Files:

snake_case

---

Packages:

lowercase

---

Interfaces:

```text
BookingRepository

PaymentService
```

---

# Observability

Every request must include:

```text
X-Request-ID
```

---

Metrics:

- API Latency
- Error Rate
- Database Query Time
- Dispatch Success Rate

---

# CI/CD Checks

Required Before Merge:

```text
Lint

Unit Tests

Security Scan

Build Success
```

---

# Future Evolution

Current:

```text
Modular Monolith
```

---

Future:

```text
Notification Service

Payment Service

Worker Service

Dispatch Service
```

Extract only when justified.

---

# Architecture Decisions

ADR-039

Clean Architecture

Status:

Accepted

---

ADR-040

sqlc + pgx

Status:

Accepted

---

ADR-041

Structured Logging

Status:

Accepted

---

ADR-042

AWS Secrets Manager

Status:

Accepted

---

ADR-043

80 Percent Test Coverage

Status:

Accepted

---

# Outcome

Defines the complete Go backend structure for Habito and serves as the implementation blueprint for engineering teams building the platform.