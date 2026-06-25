## Document Status

Draft

Version: 1.0

Owner: Operations Team

Related Documents

- [[08 Booking Lifecycle]]
- [[09 Worker Lifecycle]]
- [[10 Dispatch Lifecycle]]
- [[11 Customer App]]
- [[12 Worker App]]
- [[01 Domain Model]]

---

# Purpose

Defines the Habito Operations Console used to manage customers, workers, bookings, support, payments, and marketplace operations.

The Admin Portal serves as the operating system of Habito.

---

# Supported Roles

## Operations Executive

Responsibilities:

- Booking Management
- Worker Management
- Dispatch Monitoring

---

## Support Agent

Responsibilities:

- Ticket Handling
- Customer Support
- Complaint Resolution

---

## Finance Executive

Responsibilities:

- Payments
- Refunds
- Worker Payouts

---

## Admin

Responsibilities:

- Full Platform Access

---

## Founder

Responsibilities:

- Marketplace Monitoring
- Analytics
- Business Insights

---

# Dashboard Module

## Objective

Provide operational overview.

---

## KPI Cards

Displays:

- Active Bookings
- Completed Bookings Today
- Active Workers
- Available Workers
- Revenue Today
- Credits Consumed Today
- Open Support Tickets

---

## Operational Alerts

Displays:

- No Worker Available
- Worker No Show
- Failed Payments
- SLA Breaches

---

# Booking Management Module

## Objective

Manage booking operations.

---

## Booking List

Search By:

- Booking ID
- Customer Name
- Worker Name
- Mobile Number

---

## Filters

- Status
- Date Range
- Category
- Cluster

---

## Booking Details

Displays:

- Customer Information
- Worker Information
- Timeline
- Photos
- Credit Information

---

## Actions

- Reassign Worker
- Cancel Booking
- Create Revisit
- Restore Credit

All actions audited.

---

# Dispatch Console

## Objective

Monitor worker assignment.

---

## Displays

- Pending Assignment Queue
- Assigned Bookings
- Worker Availability

---

## Actions

- Manual Assignment
- Reassignment
- Override Dispatch

---

## Metrics

- Assignment SLA
- Dispatch Success Rate
- Re-dispatch Rate

---

# Customer Management Module

## Objective

Manage customer accounts.

---

## Displays

- Customer Profile
- Addresses
- Passes
- Bookings
- Payments
- Support History

---

## Actions

- Block Customer
- Restore Credits
- Add Notes

---

# Worker Management Module

## Objective

Manage workforce.

---

## Worker Profile

Displays:

- Personal Details
- Verification Status
- Ratings
- Performance Metrics

---

## Documents

- Aadhaar
- PAN
- Address Proof

---

## Actions

- Approve Worker
- Reject Worker
- Suspend Worker
- Reactivate Worker
- Terminate Worker

All actions audited.

---

# Finance Module

## Objective

Manage revenue and settlements.

---

## Customer Payments

Displays:

- Payment History
- Payment Status
- Refund History

---

## Refund Management

Actions:

- Approve Refund
- Reject Refund

---

## Worker Payouts

Displays:

- Pending Payouts
- Completed Payouts
- Failed Payouts

---

# Membership Module

## Objective

Manage pass operations.

---

## Displays

- Active Passes
- Expired Passes
- Pass Utilization

---

## Actions

- Credit Restoration
- Manual Credit Adjustment
- Pass Extension

All actions audited.

---

# Support Module

## Objective

Resolve customer and worker issues.

---

## Ticket Queue

Filters:

- Priority
- Status
- Category

---

## Categories

- Booking
- Payment
- Worker
- Quality
- Refund

---

## Actions

- Assign Ticket
- Escalate Ticket
- Resolve Ticket
- Close Ticket

---

# Analytics Module

## Objective

Provide business visibility.

---

## Customer Metrics

- New Customers
- Active Customers
- Repeat Customers

---

## Worker Metrics

- Active Workers
- Acceptance Rate
- Completion Rate
- Average Rating

---

## Marketplace Metrics

- Assignment Rate
- Booking Success Rate
- Cancellation Rate

---

## Financial Metrics

- Revenue
- Refunds
- Payouts

---

# Notification Module

## Objective

Manage platform communications.

---

## Displays

- Sent Notifications
- Failed Notifications

---

## Actions

- Retry Notification
- Send Broadcast (Future)

---

# Audit Module

## Objective

Track critical actions.

---

## Displays

- User
- Action
- Entity
- Timestamp

---

## Examples

- Refund Approved
- Worker Suspended
- Credit Restored
- Booking Reassigned

---

# Settings Module

## Objective

Manage platform configuration.

---

## Service Categories

Manage:

- Electrician
- Plumber
- Carpenter
- Handyman
- Car Wash

---

## Cluster Management

Manage serviceable areas.

---

## SLA Configuration

Manage:

- Assignment SLA
- Arrival SLA

---

# Role Based Access Control

## Operations

Access:

- Bookings
- Workers
- Dispatch

---

## Support

Access:

- Tickets
- Customers

---

## Finance

Access:

- Payments
- Refunds
- Payouts

---

## Admin

Full Access

---

## Founder

Read-Only Across Entire Platform

---

# Non Functional Requirements

Page Load Time:

< 2 Seconds

---

Search Response:

< 1 Second

---

Dashboard Refresh:

30 Seconds

---

Audit Log Retention:

7 Years

---

# MVP Screens

1. Login
2. Dashboard
3. Booking List
4. Booking Details
5. Dispatch Console
6. Customer List
7. Customer Details
8. Worker List
9. Worker Details
10. Payments Dashboard
11. Refund Dashboard
12. Payout Dashboard
13. Membership Dashboard
14. Support Queue
15. Ticket Details
16. Analytics Dashboard
17. Notification Center
18. Audit Logs
19. Settings

---

# Outcome

Defines the complete Habito Operations Platform and serves as the source of truth for internal operational tooling.