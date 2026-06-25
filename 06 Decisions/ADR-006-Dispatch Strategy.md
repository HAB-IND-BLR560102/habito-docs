## Status

Accepted

## Date

2026-06-22

---

# Context

The dispatch engine is responsible for connecting customers with the most suitable worker.

Dispatch quality directly impacts:

- Customer Satisfaction
- Worker Utilization
- Service Completion Rates
- Operational Efficiency

Poor dispatch decisions result in:

- Delays
- Cancellations
- Customer Churn
- Worker Dissatisfaction

Dispatch is considered a core capability of Habito.

---

# Decision

Habito will use a proximity-based intelligent dispatch model.

Worker selection will consider:

1. Category Match
2. Availability
3. Distance
4. Rating
5. Acceptance Rate
6. Current Workload

---

# Dispatch Eligibility Rules

A worker is eligible only if:

- Worker Status = Available
- Worker Category Matches Booking Category
- Worker Cluster Matches Customer Cluster
- Worker Within Dispatch Radius
- Worker Not Suspended

---

# Geographic Strategy

Launch Cluster:

Bellandur

Maximum Dispatch Radius:

5 KM

Workers outside the radius are excluded.

---

# Worker Ranking Logic

Workers are ranked using:

## Priority 1

Category Match

Mandatory.

---

## Priority 2

Distance

Nearest worker preferred.

---

## Priority 3

Rating

Higher rated workers preferred.

---

## Priority 4

Acceptance Rate

Reliable workers preferred.

---

## Priority 5

Daily Workload

Balance work distribution.

Prevent overloading the same workers.

---

# Assignment Flow

Step 1

Booking Created

---

Step 2

Dispatch Service Identifies Eligible Workers

---

Step 3

Top Ranked Worker Receives Job Request

---

Step 4

Worker Has:

60 Seconds

to accept.

---

Step 5

If accepted:

Booking Assigned

---

Step 6

If rejected or timeout:

Next Worker Selected

---

# Retry Logic

Maximum Attempts:

5 Workers

---

If all attempts fail:

Booking Status:

No Worker Available

---

Customer Notification:

Sent Immediately

---

Operations Team Alert:

Created Automatically

---

# Booking Priorities

Priority Order:

1. Gold Membership (Future)
2. Silver Membership (Future)
3. Active Pass Customers
4. General Customers

MVP:

All customers treated equally.

---

# Worker Availability States

Available

Eligible For Dispatch

---

On Job

Not Eligible

---

Offline

Not Eligible

---

Paused

Temporarily Not Eligible

---

# ETA Commitment

Target:

Worker Assigned Within 5 Minutes

---

Target:

Arrival Within 60 Minutes

for ASAP bookings.

---

# Scheduled Bookings

Supported Slots:

9-11 AM

11-1 PM

1-3 PM

3-5 PM

5-7 PM

---

Dispatch Trigger:

30 Minutes Before Slot Start

---

# Dispatch Failure Handling

Scenario:

No Worker Available

Action:

- Customer Notified
- Credit Not Consumed
- Booking Cancelled
- Support Team Alerted

---

Scenario:

Worker Cancels After Acceptance

Action:

- Immediate Re-dispatch
- Worker Cancellation Recorded

---

Scenario:

Worker No Show

Action:

- Escalation To Operations
- Customer Compensation Review

---

# Product Requirements

Customer App

- Worker Assigned
- Worker ETA
- Worker Tracking

---

Worker App

- Accept Job
- Reject Job
- Navigation
- Arrival Confirmation

---

Admin Portal

- Dispatch Dashboard
- Worker Availability
- Manual Assignment
- Dispatch Overrides
    

---

# Success Metrics

Target:

95% Successful Assignment Rate

---

Target:

5 Minute Assignment SLA

---

Target:

60 Minute Arrival SLA

---

Target:

Below 2% Worker No-Show Rate

---

# Future Enhancements

- Auto Dispatch Optimization
- Predictive Demand Forecasting
- Dynamic Worker Positioning
- Membership Priority Queues

---

# Outcome

Accepted.