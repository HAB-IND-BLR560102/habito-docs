## Document Status

Approved

Version: 1.0

Owner: CTO Office

Related Documents

- [[02 Service Architecture]]
- [[03 Security Architecture]]
- [[04 Deployment Architecture]]
- [[05 Dispatch Architecture]]
- [[01 Domain Model]]
- [[02 Event Catalog]]

---

# Purpose

Defines the high-level architecture of Habito.

This document serves as the source of truth for:

- Mobile Applications
- Admin Portal
- Backend Services
- Infrastructure
- Integrations
- Scalability Strategy

---

# Architecture Principles

## Modular Monolith First

Current Architecture:

Modular Monolith

Future:

Service Extraction Only When Required

Reason:

- Faster Development
- Lower Cost
- Simpler Operations
- Easier Debugging

---

## API First

All clients communicate through APIs.

Clients:

- Customer App
- Worker App
- Admin Portal

---

## Event Driven Internally

Important business actions generate domain events.

Examples:

- PASS_PURCHASED
- BOOKING_CREATED
- WORKER_ASSIGNED
- PAYMENT_SUCCESS
- BOOKING_COMPLETED

---

## Horizontal Scalability

Scale by adding containers.

Never scale by increasing server size first.

---

## Cloud Native

All infrastructure must be deployable through containers and Infrastructure as Code.

---

# Technology Stack

## Mobile Apps

Framework:

React Native

Applications:

- Customer App
- Worker App

---

## Admin Portal

Framework:

React

Language:

TypeScript

Hosting:

S3 + CloudFront

---

## Backend

Language:

Go

Framework:

Gin

Architecture:

Modular Monolith

---

## Database

PostgreSQL

Extensions:

- UUID
- PostGIS

Reason:

- ACID Transactions
- Reliability
- Geospatial Queries

---

## Cache

Redis

Purpose:

- OTP Storage
- Rate Limiting
- Dispatch Cache
- Session Cache

---

## Storage

AWS S3

Purpose:

- Worker Documents
- Before Photos
- After Photos

---

## CDN

CloudFront

Purpose:

- Faster Asset Delivery
- Lower S3 Latency
- Global Caching

---

## Notifications

Firebase Cloud Messaging

---

## SMS

MSG91

---

## Payments

Razorpay

---

# High Level Architecture

```text
Customer App
               \
                \
Worker App -----> ALB
                /
               /
Admin Portal

         ↓

    Go Backend

         ↓

 ┌────────────────┐
 │ PostgreSQL     │
 └────────────────┘

 ┌────────────────┐
 │ Redis          │
 └────────────────┘

 ┌────────────────┐
 │ S3             │
 └────────────────┘

         ↓

    CloudFront

         ↓

External Services

- Razorpay
- FCM
- MSG91
```

---

# Core Components

## Customer App

Responsibilities:

- Authentication
- Pass Purchase
- Booking Creation
- Booking Tracking
- Ratings
- Support

---

## Worker App

Responsibilities:

- Availability
- Job Acceptance
- GPS Check-In
- GPS Check-Out
- Photo Upload
- Earnings

---

## Admin Portal

Responsibilities:

- Dispatch Console
- Operations
- Worker Management
- Finance
- Support

---

## Backend

Responsibilities:

- Business Logic
- Validation
- Dispatch
- Payments
- Notifications
- Event Processing

---

# API Versioning

All APIs must be versioned.

Example:

```text
/api/v1/auth
/api/v1/bookings
/api/v1/passes
```

Future:

```text
/api/v2/*
```

---

# Request Architecture

Every request contains:

- Request ID
- User ID
- Device Information
- Timestamp

Header:

```text
X-Request-ID
```

Purpose:

- Traceability
- Debugging
- Auditability

---

# Event Architecture

## Domain Events

Examples:

- BOOKING_CREATED
- PAYMENT_SUCCESS
- PASS_ACTIVATED
- WORKER_ASSIGNED
- BOOKING_COMPLETED

---

## Outbox Pattern

All domain events must be written to:

```text
outbox_events
```

inside the same database transaction.

Purpose:

- Prevent Event Loss
- Reliable Event Processing

---

## Event Flow

```text
Business Transaction

↓

PostgreSQL Commit

↓

Outbox Event

↓

Background Worker

↓

Notification / Analytics
```

---

# Authentication Architecture

Method:

OTP Login

---

Access Token:

JWT

Expiry:

15 Minutes

---

Refresh Token:

30 Days

Rotation Enabled

---

# Storage Strategy

## PostgreSQL

Stores:

- Customers
- Workers
- Bookings
- Passes
- Payments
- Ratings
- Tickets

---

## Redis

Stores:

- OTP
- Sessions
- Rate Limits
- Dispatch Cache

---

## S3

Stores:

- Worker Documents
- Booking Photos

---

# Geospatial Support

Extension:

PostGIS

Used For:

- Worker Search
- Distance Calculation
- Dispatch Optimization

Functions:

- ST_DWithin
- ST_Distance

---

# Failure Handling

## Payment Failure

Pass Not Created

Booking Not Confirmed

---

## Dispatch Failure

Booking Status:

NO_WORKER_AVAILABLE

Operations Alert Generated

---

## Notification Failure

Retry Queue

3 Attempts

---

## Database Failure

Fail Request

Generate Alert

---

# Scalability Targets

Phase 1

- 1,000 Customers
- 100 Workers

---

Phase 2

- 10,000 Customers
- 500 Workers

---

Phase 3

- 100,000 Customers
- 5,000 Workers

---

# Build vs Buy

Build:

- Booking Engine
- Dispatch Engine
- Membership Engine

---

Buy:

- Payments
- SMS
- Push Notifications
- Error Monitoring

---

# Architecture Decisions

ADR-001

Modular Monolith First

---

ADR-002

PostgreSQL As Source Of Truth

---

ADR-003

CloudFront CDN

---

ADR-004

Outbox Pattern

---

ADR-005

PostGIS For Dispatch

---

# Outcome

Defines the complete high-level architecture of Habito and serves as the blueprint for all engineering and infrastructure decisions.