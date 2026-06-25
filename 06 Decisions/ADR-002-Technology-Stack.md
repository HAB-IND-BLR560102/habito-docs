## Status

Accepted

## Date

2026-06-22

## Context

Habito is a technology-first home maintenance platform targeting urban households in India.

The platform must support:

- Customer Mobile App
- Worker Mobile App
- Admin Portal 
- Internal Operations
- Marketplace Workflows
- Payments
- Real-time Tracking

The architecture must scale from:

100 users → 1,000 users → 10,000 users → 100,000+ users

without requiring a complete rewrite.

---

## Decision

Habito will adopt the following technology stack.

---

## Frontend

### Customer App

React Native

### Worker App

React Native

### Reason

- Single codebase
- Faster development
- Lower maintenance cost
- Native performance
- Large talent pool

---

## Web Applications

### Admin Portal

React + TypeScript

### Reason

- Mature ecosystem
- Component reusability
- Strong developer experience

---

## Backend

### Language

Go (Golang)

### Reason

- High performance
- Excellent concurrency
- Low infrastructure costs
- Simple deployment
- Strong long-term scalability

---

## Database

### PostgreSQL

### Reason

- ACID compliant
- Strong relational modeling
- Reliable transactions 
- Marketplace-friendly data model

---

## Cache

### Redis

### Use Cases

- OTP storage
- Session caching
- Rate limiting
- Frequently accessed data

---

## Cloud Provider

### AWS

### Services

- ECS Fargate
- RDS PostgreSQL
- ElastiCache Redis
- S3
- CloudFront
- CloudWatch
- Route53

### Reason

- Mature ecosystem
- Startup friendly
- Scales globally

---

## Authentication

### JWT Access Token

### Refresh Token

### OTP Login

### Provider

MSG91 (India)

---

## Payments

### Razorpay

### Use Cases

- Service bookings
- Memberships
- Refunds
- Worker payouts

---

## Notifications

### Firebase Cloud Messaging (FCM)

### SMS

MSG91

---

## Architecture Pattern

### Modular Monolith

Structure:

- Single deployable application
- Multiple business modules
- Shared PostgreSQL database

Modules:

- Auth
- Users
- Workers
- Bookings
- Dispatch
- Payments
- Memberships
- Notifications
- Support

### Why Not Microservices?

At MVP stage:

- Faster development
- Lower operational complexity
- Easier debugging
- Faster iteration

Microservices will be introduced only when justified by scale.

---

## API Style

REST APIs

Versioning:

/api/v1

---

## Documentation

All documentation will be maintained inside:

Habito OS

---

## Consequences

### Positive

- Faster MVP delivery
- Easier hiring
- Lower infrastructure costs
- Clear migration path

### Negative

- Future service extraction required at scale
- Larger codebase over time

---

## Outcome

Accepted and effective immediately.