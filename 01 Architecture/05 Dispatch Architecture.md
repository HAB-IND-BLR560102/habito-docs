## Document Status

Approved

Version: 2.0

Owner: CTO Office

Related Documents

- [[01 System Architecture]]
- [[02 Service Architecture]]
- [[08 Booking Lifecycle]]
- [[09 Worker Lifecycle]]
- [[10 Dispatch Lifecycle]]

---

# Purpose

Defines the worker assignment engine for Habito.

The dispatch engine is responsible for:

- Worker Discovery
- Worker Ranking
- Worker Assignment
- Retry Logic
- SLA Enforcement
- Marketplace Efficiency

This is the most important business system in Habito.

---

# Business Goals

Optimize for:

1. Fast Assignment
2. High Booking Success Rate
3. Low Customer Wait Time
4. High Worker Utilization
5. Fair Job Distribution
6. Low Operations Intervention

---

# Dispatch Principles

## Principle 1

Closest qualified worker first.

---

## Principle 2

Only available workers are eligible.

---

## Principle 3

Balance earnings across workers.

---

## Principle 4

Automate everything.

Manual dispatch only as fallback.

---

## Principle 5

Protect customer experience first.

---

# Dispatch Flow

```text
Booking Created

↓

Dispatch Requested

↓

Find Eligible Workers

↓

Rank Workers

↓

Offer Assignment

↓

Accept / Reject

↓

Assign Worker

OR

Retry Dispatch
```

---

# Worker Eligibility

Worker must satisfy:

- ACTIVE
- VERIFIED
- AVAILABLE
- Correct Category
- Correct Cluster
- Within Dispatch Radius

---

# Category Matching

Electrician Booking

↓

Electrician Worker

---

Plumber Booking

↓

Plumber Worker

---

Car Wash Booking

↓

Car Wash Worker

---

Cross-category matching is not allowed.

---

# Location Architecture

## Geospatial Engine

Database:

PostgreSQL + PostGIS

---

Functions:

```text
ST_DWithin

ST_Distance

ST_MakePoint
```

---

Indexes:

```text
GIST Index
```

Purpose:

Fast nearest-worker search.

---

# Dispatch Radius Strategy

## Attempt 1

Radius:

5 KM

---

## Attempt 2

Radius:

8 KM

---

## Attempt 3

Radius:

15 KM

---

## Final Failure

Status:

NO_WORKER_AVAILABLE

Operations Alert Created

---

# Worker Ranking Engine

Every eligible worker receives a score.

Highest score wins.

---

# Scoring Formula

```text
Score =

0.35 × GeoScore

+

0.25 × RatingScore

+

0.20 × AcceptanceScore

+

0.15 × UtilizationScore

+

0.05 × ResponseTimeScore
```

---

# Geo Score

Measures:

Distance From Customer

---

Closer Worker

↓

Higher Score

---

Weight:

35%

---

# Rating Score

Measures:

Average Customer Rating

---

Weight:

25%

---

# Acceptance Score

Measures:

Accepted Jobs ÷ Offered Jobs

---

Weight:

20%

---

# Utilization Score

Measures:

Recent Job Count

---

Goal:

Avoid assigning same worker repeatedly.

---

Weight:

15%

---

# Response Time Score

Measures:

Historical Assignment Response Time

---

Weight:

5%

---

# Assignment Lifecycle

## Step 1

Booking Created

Status:

PENDING_ASSIGNMENT

---

## Step 2

Dispatch Engine Triggered

Event:

BOOKING_CREATED

---

## Step 3

Eligible Workers Retrieved

Source:

Redis Cache

Fallback:

PostgreSQL

---

## Step 4

Workers Ranked

---

## Step 5

Top Worker Selected

---

## Step 6

Assignment Sent

Push Notification

---

## Step 7

Worker Responds

Accept

OR

Reject

---

## Step 8

Booking Updated

Status:

ASSIGNED

---

# Assignment Offer

Worker receives:

- Category
- Area
- Estimated Distance
- Booking ID

Customer details hidden until acceptance.

---

# Assignment Timeout

Worker Response Window:

60 Seconds

---

No Response

↓

Auto Reject

---

Event:

WORKER_TIMEOUT

---

# Retry Strategy

## Attempt 1

Worker A

---

Reject

↓

Attempt 2

Worker B

---

Reject

↓

Attempt 3

Worker C

---

Reject

↓

Continue

---

Maximum Attempts:

5

---

# Dispatch Failure

If all attempts fail:

Status:

NO_WORKER_AVAILABLE

---

Events:

```text
BOOKING_NO_WORKER_AVAILABLE
```

---

Actions:

- Notify Operations
- Notify Customer
- Suggest Alternate Slot

---

# Reassignment Flow

Triggers:

- Worker Cancellation
- Worker No Show
- Operations Override

---

Flow:

```text
Current Worker Removed

↓

Dispatch Re-triggered

↓

New Worker Assigned
```

---

# Worker No Show

Conditions:

Worker Assigned

↓

Arrival SLA Breached

↓

No Activity

---

Actions:

- Worker Penalty
    
- Re-dispatch
    
- Customer Notification
    

---

# Manual Dispatch

Operations Team Can:

- Assign Worker
- Reassign Worker
- Override Ranking

---

All actions audited.

---

# Redis Dispatch Cache

Purpose:

Fast dispatch decisions.

---

Cached Data:

```text
Worker Availability

Worker Location

Worker Category

Cluster Workers

Assignment State
```

---

TTL:

30 Seconds

---

# Dispatch Events

Generated Events:

```text
DISPATCH_REQUESTED

WORKER_OFFERED

WORKER_ACCEPTED

WORKER_REJECTED

WORKER_TIMEOUT

WORKER_ASSIGNED

BOOKING_NO_WORKER_AVAILABLE

BOOKING_REASSIGNED
```

---

# Outbox Integration

Dispatch events written to:

```text
outbox_events
```

---

Flow:

```text
Dispatch Action

↓

Database Commit

↓

Outbox Event

↓

Background Worker

↓

Notification / Analytics
```

---

# SLA Targets

Assignment SLA:

< 5 Minutes

---

Dispatch Success Rate:

> 95%

---

Worker Acceptance Rate:

> 90%

---

Worker Arrival SLA:

< 60 Minutes

---

No Worker Available Rate:

< 3%

---

# Analytics

Track:

- Assignment Time
- Acceptance Rate
- Rejection Rate
- Timeout Rate
- Re-dispatch Rate
- No Worker Available Rate

---

# Future Enhancements

## Phase 2

Dynamic Radius Expansion

---

## Phase 3

Predictive Dispatch

---

## Phase 4

Demand Forecasting

---

## Phase 5

AI Worker Ranking

---

# Architecture Decisions

ADR-022

Automated Dispatch First

Status:

Accepted

---

ADR-023

Weighted Worker Ranking

Status:

Accepted

---

ADR-024

PostGIS Based Worker Search

Status:

Accepted

---

ADR-025

Redis Dispatch Cache

Status:

Accepted

---

ADR-026

Multi Radius Dispatch Strategy

Status:

Accepted

---

# Outcome

Defines the dispatch engine architecture that powers worker assignment, marketplace efficiency, customer experience, and unit economics across the Habito platform.