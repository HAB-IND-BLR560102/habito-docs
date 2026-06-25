## Document Status

Draft

Version: 1.0

Owner: Engineering Team

Related Documents:

- Domain Model.md
- Booking Lifecycle.md
- Worker Lifecycle.md
- Pass Lifecycle.md

---

# Purpose

Defines all business events generated within Habito.

Events are used for:

- Analytics
- Notifications
- Audit Logs
- Monitoring
- Future Event Bus
- Future Integrations

---

# Event Naming Convention

Format:

ENTITY_ACTION

Examples:

- PASS_PURCHASED
- BOOKING_CREATED
- WORKER_ASSIGNED

---

# Customer Events

## CUSTOMER_REGISTERED

Triggered when:

Customer successfully completes OTP login for first time.

---

## CUSTOMER_PROFILE_UPDATED

Triggered when:

Customer updates profile.

---

## ADDRESS_ADDED

Triggered when:

Customer adds address.

---

## ADDRESS_UPDATED

Triggered when:

Customer updates address.

---

# Pass Events

## PASS_PURCHASED

Triggered when:

Payment successful.

---

## PASS_ACTIVATED

Triggered when:

First booking completed.

---

## PASS_CREDIT_CONSUMED

Triggered when:

Booking completed.

---

## PASS_CREDIT_RESTORED

Triggered when:

Credit returned.

---

## PASS_EXPIRED

Triggered when:

Pass validity ends.

---

## PASS_RENEWED

Triggered when:

Customer buys another pass.

---

# Booking Events

## BOOKING_CREATED

Triggered when:

Customer confirms booking.

---

## BOOKING_PENDING_ASSIGNMENT

Triggered when:

Dispatch starts.

---

## BOOKING_ASSIGNED

Triggered when:

Worker accepts booking.

---

## WORKER_EN_ROUTE

Triggered when:

Worker starts navigation.

---

## WORKER_ARRIVED

Triggered when:

Worker reaches customer.

---

## BOOKING_STARTED

Triggered when:

GPS check-in successful.

---

## BOOKING_COMPLETED

Triggered when:

GPS checkout + photos submitted.

---

## BOOKING_CLOSED

Triggered when:

Booking finalized.

---

## BOOKING_CANCELLED

Triggered when:

Booking cancelled.

---

## BOOKING_FAILED

Triggered when:

Booking cannot proceed.

---

## BOOKING_NO_WORKER_AVAILABLE

Triggered when:

Dispatch fails.

---

## BOOKING_REVISIT_CREATED

Triggered when:

Revisit generated.

---

# Worker Events

## WORKER_APPLIED

Triggered when:

Application submitted.

---

## WORKER_VERIFIED

Triggered when:

Verification complete.

---

## WORKER_TRAINED

Triggered when:

Training completed.

---

## WORKER_ACTIVATED

Triggered when:

Worker becomes active.

---

## WORKER_AVAILABLE

Triggered when:

Availability set to AVAILABLE.

---

## WORKER_ASSIGNED

Triggered when:

Booking assigned.

---

## WORKER_CHECKED_IN

Triggered when:

GPS check-in completed.

---

## WORKER_CHECKED_OUT

Triggered when:

GPS checkout completed.

---

## WORKER_SUSPENDED

Triggered when:

Worker suspended.

---

## WORKER_TERMINATED

Triggered when:

Worker terminated.

---

# Payment Events

## PAYMENT_INITIATED

Triggered when:

Razorpay order created.

---

## PAYMENT_SUCCESS

Triggered when:

Payment verified.

---

## PAYMENT_FAILED

Triggered when:

Payment failure.

---

## PAYMENT_REFUNDED

Triggered when:

Refund processed.

---

# Payout Events

## PAYOUT_GENERATED

Triggered when:

Worker payout created.

---

## PAYOUT_COMPLETED

Triggered when:

Worker paid.

---

## PAYOUT_FAILED

Triggered when:

Settlement failed.

---

# Rating Events

## RATING_SUBMITTED

Triggered when:

Customer rates worker.

---

## REVIEW_SUBMITTED

Triggered when:

Customer submits review.

---

# Support Events

## SUPPORT_TICKET_CREATED

Triggered when:

Customer contacts support.

---

## SUPPORT_TICKET_ESCALATED

Triggered when:

Ticket escalated.

---

## SUPPORT_TICKET_RESOLVED

Triggered when:

Issue resolved.

---

# Notification Events

## NOTIFICATION_SENT

Triggered when:

Notification delivered.

---

## NOTIFICATION_FAILED

Triggered when:

Delivery failed.

---

# Audit Events

## ADMIN_ACTION_PERFORMED

Triggered when:

Admin executes action.

Examples:

- Worker Suspension
- Credit Restoration
- Refund Approval

---

# Event Metadata Standard

Every event should contain:

- Event ID
- Event Name
- Entity Type
- Entity ID
- Timestamp
- Actor Type
- Actor ID
- Metadata

---

# Event Storage Strategy

MVP:

Store events in PostgreSQL.

Future:

Publish events to event bus.

Possible Future:

- Kafka
- AWS EventBridge
- SNS/SQS

---

# Outcome

Defines all business events generated across Habito and acts as the foundation for analytics, notifications, and future event-driven architecture.