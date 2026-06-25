## Document Status

Draft

Version: 1.0

Owner: Product Team

Related Documents

- [[ADR-003-Business-Model]]
- [[ADR-004-Membership Strategy]]
- [[ADR-003-Business-Model]]
- [[06 Customer Journey]]

---

# Purpose

Defines the complete lifecycle of a Habito Pass from purchase to expiry.

Serves as source of truth for:

- Product
- Engineering
- Finance
- Analytics
- Operations

---

# Pass Overview

Habito Pass

Price:

₹299

Includes:

- 3 Visit Credits
- 30 Minutes Per Visit

Categories:

- Electrician
- Plumber
- Carpenter
- Handyman
- Car Wash

---

# Pass State Machine

Created

↓

Payment Pending

↓

Purchased

↓

Activated

↓

Partially Consumed

↓

Fully Consumed

OR

Expired

---

# State Definitions

## Payment Pending

Payment initiated.

Pass not created.

Credits not allocated.

---

## Purchased

Payment successful.

Pass issued.

Credits allocated.

Activation pending.

Activation Window:

90 Days

---

## Activated

First completed booking.

30-day validity begins.

---

## Partially Consumed

Credits Used:

1 or 2

Credits Remaining:

2 or 1

---

## Fully Consumed

Credits Remaining:

0

Eligible for renewal.

---

## Expired

Validity exceeded.

Unused credits forfeited.

Pass closed.

---

# Purchase Flow

Customer

↓

Select Pass

↓

Razorpay Checkout

↓

Payment Success

↓

Pass Created

↓

3 Credits Allocated

↓

Status = Purchased

---

# Activation Rules

Pass activation does not happen immediately.

Activation Trigger:

First Completed Booking

Example:

Purchase Date:

1 July

Booking Completion:

20 August

Pass Active:

20 August

Pass Expiry:

19 September

---

# Credit Rules

Each Pass Contains:

3 Credits

---

## Consumption Rule

1 Completed Visit

=

1 Credit

---

## Multiple Tasks Rule

Multiple small tasks within:

30 Minutes

Still consume:

1 Credit

Example:

- Switch Repair
- Light Replacement
- Fan Tightening

Single Visit

Single Credit

---

# Credit Consumption Flow

Booking Created

↓

Worker Assigned

↓

Service Completed

↓

Customer Confirmation

↓

Credit Consumed

↓

Pass Updated

---

# Credit Reversal Rules

## No Worker Available

Credit Not Consumed

---

## Worker Rejects

Credit Not Consumed

---

## Worker No Show

Credit Returned

---

## Booking Cancelled Before Assignment

Credit Not Consumed

---

## Quality Failure Approved

Either:

- Credit Restored

OR

- Free Revisit Issued

---

# Expiry Rules

## Unactivated Pass

Purchase Date

↓

90 Days

↓

Expired

↓

Credits Forfeited

---

## Activated Pass

Activation Date

↓

30 Days

↓

Expired

↓

Credits Forfeited

---

# Multiple Active Passes

Allowed.

Each pass maintains:

- Independent Credits
- Independent Expiry
- Independent Usage History

---

# Renewal Rules

Customer may purchase:

- New Pass
- Future Membership

Any time.

---

# Notifications

## Purchase Success

Immediate

---

## Pass Activated

Immediate

---

## 1 Credit Remaining

Immediate

---

## 7 Days Before Expiry

Reminder

---

## 1 Day Before Expiry

Reminder

---

## Pass Expired

Immediate

---

# Analytics Events

- PASS_PURCHASED
- PASS_ACTIVATED
- PASS_CREDIT_CONSUMED
- PASS_EXPIRED
- PASS_RENEWED

---

# Edge Cases

## Payment Success But Pass Missing

Automatic Reconciliation

Admin Alert

---

## Duplicate Payment

Refund Workflow

---

## Never Activated

Reminder Campaigns

Expiry Notifications

---

## Multiple Active Passes

Supported

Credits tracked independently

---

# Product Requirements

Customer App:

- Purchase Pass
- View Credits
- View Expiry
- View Usage History

Admin Portal:

- Pass Search
- Pass Analytics
- Credit Adjustments
- Credit Restoration

Backend:

- Pass
- Pass Credit Ledger
- Pass Usage History

---

# Success Metrics

Pass Utilization Rate > 80%

Repeat Purchase Rate > 25%

Pass Activation Rate > 70%

---

# Outcome

Defines the commercial lifecycle of the Habito Pass and acts as the foundation for payments, credits, renewals, and revenue tracking.