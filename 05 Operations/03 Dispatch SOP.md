## Document Status

Approved

Version: 1.0

Owner: Operations Team

## Related Documents

- [[05 Operations/02 Booking Fulfillment SOP]]
- [[02 Product/08 Worker Lifecycle]]
- [[01 Architecture/05 Dispatch Architecture]]
- [[03 Engineering/04 State Machines]]
- [[06 Decisions/ADR-006 Dispatch Strategy]]

---

# Purpose

Defines the process for assigning bookings to workers efficiently and reliably.

This SOP ensures:

- Fast Assignment
- High Booking Fulfillment Rate
- Fair Worker Distribution
- Low Customer Wait Times

---

# Scope

Applies To:

- Electrician Services
- Plumbing Services
- Carpentry Services
- Handyman Services
- Car Wash Services

---

# Dispatch Objectives

Primary Goals:

- Assign Worker Within 5 Minutes
- Maximize Fulfillment Rate
- Minimize Travel Time
- Maintain Worker Utilization
- Balance Worker Earnings

---

# Dispatch Workflow

```text
Booking Created
        ↓
Find Eligible Workers
        ↓
Rank Workers
        ↓
Offer Assignment
        ↓
Worker Response
        ↓
Accepted?
      ↙       ↘
    Yes        No
     ↓          ↓
 Assigned     Retry
     ↓
 Customer Notified
```

---

# Booking Status

Initial Status:

```text
PENDING_ASSIGNMENT
```

Dispatch Status:

```text
DISPATCH_IN_PROGRESS
```

Successful Assignment:

```text
ASSIGNED
```

Failure:

```text
NO_WORKER_AVAILABLE
```

---

# Worker Eligibility Rules

Worker must satisfy all:

- Active Status
- Online
- Category Match
- Not On Active Job
- Within Search Radius
- Not Suspended

---

# Search Radius Strategy

## Round 1

Radius:

```text
5 KM
```

Response Window:

```text
60 Seconds
```

---

## Round 2

Radius:

```text
8 KM
```

Response Window:

```text
60 Seconds
```

---

## Round 3

Radius:

```text
15 KM
```

Response Window:

```text
60 Seconds
```

---

## Final Stage

Manual Dispatch Queue

---

# Worker Ranking Algorithm

Workers are ranked using:

## Distance

Weight:

40%

---

## Rating

Weight:

20%

---

## Acceptance Rate

Weight:

20%

---

## Recent Utilization

Weight:

10%

---

## Completion Rate

Weight:

10%

---

# Assignment Offer

Worker Receives:

- Category
- Area
- Distance
- Estimated Duration

Worker does NOT see:

- Customer Phone
- Exact Address

Until Assignment Accepted

---

# Worker Response

Response Window:

```text
60 Seconds
```

---

## Accept

System Actions:

- Lock Worker
- Update Booking
- Notify Customer
- Create Timeline Event

Status:

```text
ASSIGNED
```

---

## Reject

System Actions:

- Record Rejection
- Offer Next Worker

---

## Timeout

System Actions:

- Record Timeout
- Offer Next Worker

---

# Worker Locking

Once Accepted:

Worker Becomes:

```text
UNAVAILABLE
```

Until:

```text
COMPLETED

or

CANCELLED
```

---

# Dispatch Retry Logic

Maximum Attempts:

```text
3 Automatic Rounds
```

Process:

```text
5 KM
 ↓
8 KM
 ↓
15 KM
 ↓
Manual Dispatch
```

---

# Manual Dispatch

Triggered When:

- No Worker Accepted
- No Eligible Workers Found
- System Dispatch Failed

---

## Operations Actions

- Review Worker Pool
- Contact Workers
- Force Assign Worker

---

# Force Assignment

Allowed For:

- VIP Customers
- SLA Breaches
- High Priority Cases

Approval Required:

Operations Manager

---

# No Worker Available Process

Condition:

No Assignment After All Rounds

---

Status:

```text
NO_WORKER_AVAILABLE
```

---

System Actions:

- Notify Customer
- Notify Operations
- Generate Incident

---

# Dispatch SLA

## First Offer

Within:

```text
30 Seconds
```

---

## Successful Assignment

Within:

```text
5 Minutes
```

---

## Manual Dispatch

Within:

```text
10 Minutes
```

---

# Dispatch Monitoring Dashboard

Track:

- Pending Assignments
- Average Assignment Time
- Assignment Success Rate
- Worker Availability
- Dispatch Failures
- Manual Dispatch Count

---

# Dispatch Failure Types

## No Workers Available

No eligible workers found.

---

## No Worker Accepted

Workers rejected or timed out.

---

## System Error

Dispatch service failure.

---

## Worker Unreachable

Accepted but unreachable.

---

# Escalation Matrix

## Level 1

Operations Executive

---

## Level 2

Operations Manager

---

## Level 3

Founder / Admin

---

# Audit Requirements

Store:

- Search Radius Used
- Workers Evaluated
- Ranking Scores
- Assignment Attempts
- Worker Responses
- Dispatch Outcome

Retention:

7 Years

---

# Metrics Dashboard

Track:

- Assignment Success Rate
- Average Assignment Time
- Worker Acceptance Rate
- Worker Rejection Rate
- Timeout Rate
- Manual Dispatch %
- No Worker Available %

---

# Future Enhancements

Phase 2:

- Predictive Dispatch
- Demand Forecasting
- Dynamic Radius Expansion
- AI Worker Ranking

---

# Outcome

Defines the complete dispatch process for Habito, ensuring fast worker assignment, high fulfillment rates, fair worker distribution, and SLA compliance.