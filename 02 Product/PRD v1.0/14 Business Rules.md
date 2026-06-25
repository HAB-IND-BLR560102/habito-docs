## Document Status

Draft

Version: 1.0

Owner: Product Team

Related Documents

- [[07 Pass Lifecycle]]
- [[08 Booking Lifecycle]] 
- [[09 Worker Lifecycle]]
- [[10 Dispatch Lifecycle]]
- [[11 Customer App]]
- [[12 Worker App]]

---

# Purpose

Defines all business rules enforced by the Habito platform.

Business Rules are mandatory system constraints and must be enforced by backend services.

Frontend validation alone is insufficient.

---

# Customer Rules

## BR-001 Customer Registration

A customer account is created only after successful OTP verification.

---

## BR-002 Mobile Number Uniqueness

A mobile number may belong to only one customer account.

---

## BR-003 Account Status

Blocked customers cannot:

- Purchase Passes
- Create Bookings
- Submit Ratings
- Raise Support Tickets

---

## BR-004 Service Availability

Customers can only create bookings in serviceable clusters.

---

# Pass Rules

## BR-101 Pass Purchase

A pass is created only after successful payment verification.

---

## BR-102 Pass Credits

Each Habito Pass contains:

- 3 Credits

at creation.

---

## BR-103 Credit Consumption

1 Completed Booking = 1 Credit Consumed

---

## BR-104 Credit Consumption Timing

Credits are consumed only after:

Booking Status = COMPLETED

---

## BR-105 Credit Restoration

Credits may be restored when:

- Worker No Show
- Approved Quality Complaint
- Operations Override
- Failed Service Resolution

---

## BR-106 Pass Activation

Pass activates on:

First Completed Booking

---

## BR-107 Activated Pass Expiry

Activated Pass validity:

30 Days

---

## BR-108 Unactivated Pass Expiry

Unactivated Pass validity:

90 Days from purchase date.

---

## BR-109 Credit Consumption Priority

When multiple active passes exist:

Consume credits from:

Earliest Expiring Pass First

(FEFO Strategy)

---

## BR-110 Expired Credits

Unused credits expire with the pass.

Expired credits cannot be restored automatically.

---

# Booking Rules

## BR-201 Active Pass Required

Customer must have:

- Active Pass
- Available Credits

before booking.

---

## BR-202 Address Required

Every booking requires a valid service address.

---

## BR-203 Serviceable Area Validation

Address must belong to an active Habito cluster.

---

## BR-204 Booking Creation

Booking enters:

CREATED

state after customer confirmation.

---

## BR-205 Single Active Booking

MVP Restriction:

Customer may have only one active booking at a time.

Active statuses include:

- CREATED
- PENDING_ASSIGNMENT
- ASSIGNED
- WORKER_EN_ROUTE
- WORKER_ARRIVED
- IN_PROGRESS

---

## BR-206 Booking Completion Validation

Booking completion requires:

- GPS Check-In
- GPS Check-Out
- Before Photo
- After Photo

---

## BR-207 Customer Cancellation

Customer may cancel freely before assignment.

---

## BR-208 Post Assignment Cancellation

Cancellation after assignment requires operations review.

Worker compensation may apply.

---

## BR-209 Booking Revisit

Revisits may be created only by:

- Operations
- Support Team

---

# Dispatch Rules

## BR-301 Worker Eligibility

Worker must:

- Be ACTIVE
- Be AVAILABLE
- Match Category
- Match Cluster
- Be within dispatch radius

---

## BR-302 Assignment Radius

Maximum worker assignment radius:

5 KM

---

## BR-303 Worker Response Window

Assignment response timeout:

60 Seconds

---

## BR-304 Dispatch Attempts

Maximum automatic assignment attempts:

5 Workers

---

## BR-305 Dispatch Failure

After 5 failed attempts:

Booking Status:

NO_WORKER_AVAILABLE

---

## BR-306 Manual Assignment

Operations may manually assign workers.

All assignments must be audited.

---

# Worker Rules

## BR-401 Verification Required

Worker must complete:

- Identity Verification
- Address Verification
- Training

before activation.

---

## BR-402 Availability Rule

Only AVAILABLE workers may receive assignments.

---

## BR-403 GPS Check-In Rule

Worker must be within:

100 Meters

of customer location.

---

## BR-404 Photo Upload Rule

Mandatory:

- Before Photo
- After Photo

Completion blocked if missing.

---

## BR-405 Worker Suspension

Worker may be suspended for:

- Fraud
- Theft
- Safety Violations
- Repeated Complaints
- Excessive Cancellations

---

## BR-406 Worker Termination

Only Admin may terminate workers.

Termination is irreversible.

---

# Payment Rules

## BR-501 Payment Verification

All payments must pass Razorpay signature validation.

---

## BR-502 Duplicate Payments

Duplicate payments must be flagged for reconciliation review.

---

## BR-503 Refund Approval

Refunds require approval from:

- Finance  

OR

- Admin

---

## BR-504 Refund Window

Refunds may only be processed against successful payments.

---

# Support Rules

## BR-601 Ticket Creation

Every support interaction creates a ticket.

---

## BR-602 Ticket Ownership

Each ticket must have one active owner.

---

## BR-603 Ticket Escalation

Tickets exceeding SLA must be escalated.

---

## BR-604 Ticket Closure

Only assigned agent or admin may close tickets.

---

# Security Rules

## BR-701 JWT Authentication

All authenticated APIs require valid JWT.

---

## BR-702 Role Based Access Control

Users may access only resources permitted by their role.

---

## BR-703 Audit Logging

Mandatory audit actions:

- Refund Approval
- Credit Restoration
- Worker Suspension
- Worker Termination
- Booking Cancellation
- Manual Assignment

---

# Analytics Rules

## BR-801 Event Generation

Every major state transition must emit an event.

Examples:

- PASS_PURCHASED
- BOOKING_CREATED
- WORKER_ASSIGNED
- BOOKING_COMPLETED

---

## BR-802 Immutable Analytics

Business events cannot be modified after creation.

Corrections require compensating events.

---

# Compliance Rules

## BR-901 Data Retention

Audit logs retained for:

7 Years

---

## BR-902 PII Protection

Customer and worker PII must be protected and access controlled.

---

# Future Rules (Not MVP)

- Membership Tiers
- Referral Rewards
- Wallet Balance
- Dynamic Pricing
- Priority Booking
- Surge Pricing
- Loyalty Programs

---

# Outcome

Defines the mandatory business constraints enforced by the Habito platform and serves as the source of truth for backend validation logic, operations policies, and workflow enforcement.