## Document Status

Approved

Version: 2.0

Owner: CTO Office

Related Documents

- [[01 System Architecture]]
- [[05 Dispatch Architecture]]
- [[02 Service Architecture]]
- [[11 Customer App]]
- [[12 Worker App]]

---

# Purpose

Defines how Habito delivers real-time and near real-time experiences.

This document covers:

- Push Notifications
- Polling
- State Synchronization
- Assignment Updates
- Booking Status Updates
- Future WebSocket Strategy

---

# Realtime Philosophy

## MVP Principle

Keep architecture simple.

Use:

- REST APIs
- Polling
- Push Notifications

Avoid:

- WebSockets
- MQTT
- Continuous Location Streaming

until business requirements justify complexity.

---

# Why Not WebSockets

Current Scale:

```text
1,000 Customers

100 Workers

500 Bookings Per Day
```

WebSockets add:

- Infrastructure Complexity
- Connection Management
- Scaling Challenges
- Operational Overhead

without significant business value.

---

# Realtime Requirements

## Customer Needs

Customer wants to know:

- Booking Created
- Worker Assigned
- Worker En Route
- Worker Arrived
- Booking Started
- Booking Completed
- Support Updates

---

## Worker Needs

Worker wants to know:

- New Assignment
- Assignment Cancelled
- Reassignment
- Payout Updates

---

## Operations Needs

Operations wants visibility into:

- Pending Dispatches
- Worker Availability
- SLA Breaches
- Failed Assignments

---

# Realtime Strategy

## Primary Mechanism

Push Notifications

---

## Secondary Mechanism

Polling

---

## Source Of Truth

Backend APIs

Always.

---

# Notification Architecture

## Provider

Firebase Cloud Messaging

FCM

---

## SMS Provider

MSG91

---

# Notification Categories

## Customer Notifications

Events:

```text
BOOKING_CREATED

WORKER_ASSIGNED

WORKER_ARRIVED

BOOKING_COMPLETED

PASS_EXPIRING
```

---

## Worker Notifications

Events:

```text
ASSIGNMENT_OFFERED

ASSIGNMENT_CANCELLED

PAYOUT_PROCESSED

PROFILE_VERIFIED
```

---

## Operations Notifications

Events:

```text
DISPATCH_FAILED

WORKER_NO_SHOW

PAYMENT_FAILURE

SLA_BREACH
```

---

# Event Propagation Flow

```text
Business Event

↓

Outbox Event

↓

Background Worker

↓

Notification Module

↓

FCM

↓

Mobile Device
```

---

# Customer App Polling

Polling Interval:

30 Seconds

---

Used For:

- Booking Status
- Booking Details
- Pass Information

---

# Worker App Polling

Polling Interval:

15 Seconds

---

Used For:

- Assignment Queue
- Assignment Status
- Earnings Updates

---

# Admin Portal Polling

Dashboard Refresh:

30 Seconds

---

Dispatch Queue Refresh:

15 Seconds

---

Operations View Refresh:

30 Seconds

---

# Booking State Synchronization

## Source Of Truth

Booking Service

---

Customer Never Trusts:

- Local Device State
- Cached Data

---

Flow:

```text
Customer Opens Booking

↓

API Request

↓

Latest Status Returned

↓

UI Updated
```

---

# Assignment Flow

Worker Receives:

Push Notification

↓

Opens App

↓

Assignment API Called

↓

Latest Assignment Retrieved

↓

Worker Responds

````

---

# Booking Timeline

Supported Statuses:

```text id="v1d4gr"
PENDING_ASSIGNMENT

ASSIGNED

WORKER_EN_ROUTE

WORKER_ARRIVED

IN_PROGRESS

COMPLETED

CANCELLED
````

---

# Location Sharing

## MVP

Not Supported

Customer cannot view worker location.

---

Reason

Operational complexity exceeds customer value.

---

# Worker Location Storage

MVP:

Only dispatch location updates.

---

Purpose:

- Worker Discovery
- Dispatch Ranking

---

Visible To:

- Dispatch Engine
- Operations

---

Not Visible To:

- Customers

---

# Offline Handling

## Customer App

When Offline:

Show:

```text
Unable To Refresh

Pull To Retry
```

---

## Worker App

When Offline:

Show:

```text
Network Unavailable

Reconnect To Continue
```

---

# Failure Handling

## FCM Failure

Retry:

3 Times

---

Fallback:

SMS

Critical Events Only

---

## Polling Failure

Automatic Retry

Exponential Backoff

---

## Notification Queue Failure

Background Worker Retry

---

# Performance Targets

Notification Delivery:

< 10 Seconds

---

Assignment Visibility:

< 15 Seconds

---

Booking Update Visibility:

< 30 Seconds

---

Dashboard Update Visibility:

< 30 Seconds

---

# Future Evolution

## Phase 1

Push + Polling

Current

---

## Phase 2

Server Sent Events

Optional

---

## Phase 3

WebSockets

When:

- 10,000+ Customers
- High Concurrent Activity

---

## Phase 4

Live Worker Tracking

When:

- Proven Customer Need
- Operational Justification

---

# WebSocket Adoption Criteria

Only Introduce When:

- Polling Costs Become Significant
- Real-Time Tracking Required
- High Concurrent Connections Justified

---

Do Not Introduce For:

- Resume Driven Development
- Premature Optimization
- Theoretical Scale


---

# Realtime Decisions

ADR-027

Polling Over WebSockets

Status:

Accepted

---

ADR-028

Push Notifications For State Changes

Status:

Accepted

---

ADR-029

No Live Tracking In MVP

Status:

Accepted

---

ADR-030

Backend As Source Of Truth

Status:

Accepted

---

# Outcome

Defines the realtime communication architecture for Habito, balancing customer experience, operational simplicity, infrastructure cost, and scalability while avoiding unnecessary complexity in the MVP stage.