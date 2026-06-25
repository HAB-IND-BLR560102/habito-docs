## Document Status

Approved

Version: 1.0

Owner: Operations Team

## Related Documents

- [[05 Operations/03 Dispatch SOP]]
- [[02 Product/06 Booking Lifecycle]]
- [[01 Architecture/05 Dispatch Architecture]]
- [[04 Design/02 Customer App UX]]
- [[04 Design/03 Worker App UX]]

---

# Purpose

Defines the end-to-end process for fulfilling a customer booking from creation to successful completion.

This SOP ensures:

- Fast Assignment
- Reliable Service Delivery
- Consistent Customer Experience
- SLA Compliance

---

# Scope

Applies To:

- Electrician Services
- Plumbing Services
- Carpentry Services
- Handyman Services
- Car Wash Services

---

# Fulfillment Lifecycle

```text
Booking Created
        ↓
Dispatch Started
        ↓
Worker Assigned
        ↓
Worker Travels
        ↓
Worker Arrives
        ↓
Service Executed
        ↓
Service Completed
        ↓
Customer Rating
```

---

# Success Metrics

## Booking Success Rate

Target: 95%

---

## Assignment Success Rate

Target: 90%

---

## Average Assignment Time

Target: < 5 Minutes

---

## Customer Rating

Target: 4.5+

---

# Booking Status Flow

```text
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
```

Alternative Outcomes:

```text
CANCELLED

NO_WORKER_AVAILABLE
```

---

# Stage 1: Booking Creation

Triggered By:

Customer App

---

## Validation Checks

- Active Pass Exists
- Credits Available
- Service Category Valid
- Address Available

---

## Booking Created

Status:

```text
PENDING_ASSIGNMENT
```

---

## System Actions

- Create Booking Record
- Create Timeline Entry
- Publish Booking Created Event
- Trigger Dispatch Engine

---

# Stage 2: Dispatch Initiation

Triggered By:

Dispatch Service

---

## System Actions

Find Workers Based On:

- Category Match
- Availability
- Distance
- Rating
- Acceptance Rate

---

Status:

```text
DISPATCH_IN_PROGRESS
```

---

# Stage 3: Worker Assignment

## Assignment Offer

Worker Receives:

- Customer Area
- Service Category
- Expected Duration

---

## Worker Response Window

60 Seconds

---

### Accepted

Status:

```text
ASSIGNED
```

System Actions:

- Lock Worker
- Notify Customer
- Start Journey Tracking

---

### Rejected

System Actions:

- Offer Next Worker

---

### Timeout

System Actions:

- Offer Next Worker

---

# Stage 4: Worker En Route

Status:

```text
WORKER_EN_ROUTE
```

---

## Customer Sees

- Worker Name
- Rating
- ETA
- Contact Option

---

## Worker Actions

- Start Navigation
- Travel To Location

---

# Stage 5: Worker Arrival

Triggered By:

Worker Check-In

---

## Validation

- GPS Verification
- Active Assignment

---

Status:

```text
WORKER_ARRIVED
```

---

## System Actions

- Notify Customer
- Record Arrival Time

---

# Stage 6: Service Execution

Status:

```text
IN_PROGRESS
```

---

## Worker Actions

### Before Service

Upload:

- Before Photos

---

### During Service

Perform Assigned Work

---

### After Service

Upload:

- After Photos

---

# Stage 7: Service Completion

Triggered By:

Worker Check-Out

---

## Completion Requirements

- Check-In Completed
- Before Photos Uploaded
- After Photos Uploaded

---

Status:

```text
COMPLETED
```

---

## System Actions

- Record Completion Time
- Consume Pass Credit
- Trigger Rating Request
- Trigger Analytics Events

---

# Stage 8: Customer Rating

Customer Receives:

Rating Request

---

## Rating Scale

1–5 Stars

---

## Optional

- Review
- Feedback

---

# No Worker Available Process

Condition:

No Eligible Worker Found

---

Status:

```text
NO_WORKER_AVAILABLE
```

---

## System Actions

- Notify Customer
- Create Operations Alert

---

## Operations Actions

- Manual Assignment Attempt
- Escalation Review

---

# Cancellation Process

## Customer Cancellation

Allowed Before:

```text
WORKER_ARRIVED
```

---

Status:

```text
CANCELLED
```

---

## System Actions

- Release Worker
- Restore Credit
- Notify Worker

---

# Incident Handling

Examples:

- Worker No Show
- Customer Unreachable
- Worker Misconduct
- Service Dispute

---

## Escalation

```text
Operations Team
        ↓
Operations Manager
        ↓
Founder
```

---

# SLA Targets

## Assignment

< 5 Minutes

---

## Arrival

< 60 Minutes

---

## Customer Support Response

< 15 Minutes

---

## Incident Resolution

< 24 Hours

---

# Metrics Dashboard

Track:

- Bookings Created
- Assignment Success Rate
- Average Assignment Time
- Completion Rate
- Cancellation Rate
- Customer Rating
- No Worker Available %

---

# Audit Requirements

Store:

- Booking Timeline
- Worker Actions
- Customer Actions
- Notifications
- Photos
- Status Changes

Retention:

7 Years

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

# Outcome

Defines the complete booking fulfillment process for Habito from booking creation to service completion, ensuring operational consistency, customer satisfaction, and SLA compliance.