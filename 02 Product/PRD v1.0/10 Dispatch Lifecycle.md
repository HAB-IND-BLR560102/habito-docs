## Document Status

Draft

Version: 1.0

Owner: Operations Team

Related Documents

- [[ADR-006-Dispatch Strategy]]
- [[08 Booking Lifecycle]]
- [[09 Worker Lifecycle]]
- [[00 Glossary]]


---

# Purpose

Defines how Habito assigns workers to customer bookings.

Serves as the source of truth for:

- Dispatch Engine
- Worker Assignment
- Operations Team
- Admin Portal
- Marketplace Analytics

---

# Dispatch Overview

Dispatch is the process of matching a booking with the most suitable available worker.

The goal is to:

- Maximize assignment success
- Minimize customer wait time
- Balance worker utilization
- Maintain service quality

---

# Dispatch Trigger

Dispatch starts when:

Booking Status:

PENDING_ASSIGNMENT

---

# Worker Eligibility Rules

Worker must satisfy all conditions:

- Status = ACTIVE
- Availability = AVAILABLE
- Category Match
- Cluster Match
- Within Dispatch Radius
- Not Suspended

---

# Geographic Rules

Launch Cluster:

Bellandur

---

Maximum Dispatch Radius:

5 KM

---

Workers outside radius:

Not Eligible

---

# Worker Ranking Algorithm

Workers are ranked using:

Priority 1:

Category Match

Mandatory

---

Priority 2:

Distance

Nearest first

---

Priority 3:

Worker Rating

Higher preferred

---

Priority 4:

Acceptance Rate

Higher preferred

---

Priority 5:

Current Daily Workload

Lower preferred

---

# Assignment Flow

Booking Created

↓

Status:

PENDING_ASSIGNMENT

↓

Eligible Workers Identified

↓

Workers Ranked

↓

Top Worker Selected

↓

Dispatch Request Sent

---

# Worker Response Window

Worker has:

60 Seconds

to respond.

---

# Accept Flow

Worker Accepts

↓

Booking Assigned

↓

Status:

ASSIGNED

↓

Customer Notified

---

# Reject Flow

Worker Rejects

↓

Worker Logged

↓

Next Worker Selected

---

# Timeout Flow

No Response

↓

Worker Logged

↓

Next Worker Selected

---

# Retry Logic

Maximum Attempts:

5 Workers

---

After Fifth Failure

↓

Status:

NO_WORKER_AVAILABLE

↓

Customer Notified

↓

Support Alert Generated

---

# Scheduled Booking Dispatch

Dispatch Trigger:

30 Minutes Before Slot Start

---

Example

Slot:

11 AM – 1 PM

Dispatch Starts:

10:30 AM

---

# ASAP Booking Dispatch

Dispatch Trigger:

Immediately

---

Target Assignment SLA:

5 Minutes

---

# Re-dispatch Flow

Trigger Examples:

- Worker Cancels
- Worker No Show
- Worker Becomes Unavailable

---

Process

Booking Returned To:

PENDING_ASSIGNMENT

↓

Dispatch Restarts

---

# Manual Assignment

Operations Team may:

- Assign Worker
- Override Dispatch
- Reassign Worker

All actions logged.

---

# Dispatch Failure Flow

Scenario:

No Worker Available

---

Actions

- Customer Notified
- Credit Preserved
- Support Alert Created

---

Customer Options

- Choose Different Slot
- Retry Later
- Contact Support

---

# ETA Calculation

ETA Based On:

- Worker Location
- Traffic Data
- Distance

Displayed To Customer.

---

# Notifications

Worker Assignment

Worker En Route

Worker Arrived

Assignment Failed

Re-dispatch Started

---

# Analytics Events

DISPATCH_STARTED

WORKER_REQUESTED

WORKER_ACCEPTED

WORKER_REJECTED

WORKER_TIMEOUT

WORKER_ASSIGNED

DISPATCH_FAILED

REDISPATCH_STARTED

---

# Marketplace Metrics

Assignment Rate

Target:

95%+

---

Assignment SLA

Target:

≤ 5 Minutes

---

Arrival SLA

Target:

≤ 60 Minutes

---

Average Re-dispatch Rate

Target:

< 5%

---

# Admin Actions

View Assignment Queue

Manual Assignment

Reassign Worker

Override Assignment

Pause Dispatch

---

# Future Enhancements

Not MVP

- Predictive Dispatch
- Demand Forecasting
- Dynamic Radius
- Membership Priority Queues
- Worker Heatmaps

---

# Outcome

Defines the complete worker assignment process and serves as the foundation for Habito's marketplace operations.