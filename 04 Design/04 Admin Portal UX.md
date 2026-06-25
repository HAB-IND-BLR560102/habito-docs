## Document Status

Approved

Version: 1.0

Owner: Product Team

Related Documents

- [[01 Design System]]
- [[05 Dispatch Architecture]]
- [[09 Worker Lifecycle]]
- Support Operations

---

# Purpose

Defines the complete Admin Portal experience for Habito.

This document serves as the source of truth for:

- Operations Dashboard
- Dispatch Management
- Worker Management
- Customer Support
- Finance Operations
- Reporting

---

# UX Principles

## Principle 1

Operations should identify issues within seconds.

---

## Principle 2

Critical actions require minimal clicks.

---

## Principle 3

All actions must be auditable.

---

## Principle 4

Real-time operational visibility.

---

# Primary Users

## Operations Team

Responsibilities:

- Dispatch Monitoring
- Worker Assignment
- SLA Management

---

## Support Team

Responsibilities:

- Ticket Resolution    
- Customer Assistance

---

## Finance Team

Responsibilities:

- Payments    
- Refunds
- Reconciliation

---

## Admin

Responsibilities:

- Platform Management    
- User Management
- Reporting

---

# Navigation Structure

Sidebar Navigation

```text
Dashboard

Bookings

Workers

Customers

Passes

Support

Payments

Analytics

Settings
```

---

# Dashboard

## Operations Dashboard

Displays:

- Active Bookings
- Pending Assignments
- Online Workers
- Dispatch Failures
- Open Tickets
- Revenue Summary

Actions:

- View Details
- Navigate To Module

---

# Booking Management

## Booking List

Filters:

- Status
- Category
- Date
- Worker
- Customer

Actions:

- View Booking
- Reassign Worker
- Cancel Booking

---

## Booking Details

Displays:

- Customer Details
- Worker Details
- Booking Timeline
- Photos
- Activity Log

Actions:

- Reassign
- Escalate
- Refund

---

# Dispatch Center

## Dispatch Dashboard

Displays:

- Pending Assignments
- Worker Queue
- Failed Dispatches

Actions:

- Manual Assignment
- Force Reassignment


---

## Manual Assignment

Displays:

- Eligible Workers
- Worker Ratings
- Distance
- Availability

Actions:

- Assign Worker

---

# Worker Management

## Worker List

Displays:

- Name
- Category
- Status
- Rating
- Availability

Filters:

- Category
- Status
- Verification

---

## Worker Profile

Displays:

- Personal Information
- Documents
- Ratings
- Earnings
- Booking History

Actions:

- Verify
- Suspend
- Terminate

---

## Worker Verification

Displays:

- Aadhaar
- PAN
- Address Proof

Actions:

- Approve
- Reject

---

# Customer Management

## Customer List

Displays:

- Name
- Mobile Number
- Active Pass
- Lifetime Bookings

Actions:

- View Profile

---

## Customer Profile

Displays:

- Pass History
- Booking History
- Support History

Actions:

- Restore Credits
- Escalate Support

---

# Pass Management

## Pass Dashboard

Displays:

- Active Passes
- Expired Passes
- Credits Consumed

Actions:

- View Details

---

## Pass Details

Displays:

- Customer
- Credits Remaining
- Usage History

Actions:

- Restore Credits
- Cancel Pass

---

# Support

## Ticket Queue

Displays:

- Open Tickets
- Priority
- Assigned Agent

Filters:

- Status
- Priority

Actions:

- Open Ticket

---

## Ticket Details

Displays:

- Customer
- Booking
- Conversation History

Actions:

- Reply
- Escalate
- Close Ticket

---

# Payments

## Payment Dashboard

Displays:

- Revenue
- Failed Payments
- Refund Requests

Actions:

- View Transactions

---

## Payment Details

Displays:

- Payment Information    
- Razorpay Reference
- Audit Trail

Actions:

- Approve Refund

---

## Refund Processing

Displays:

- Reason    
- Amount
- History

Actions:

- Approve
- Reject

---

# Analytics

## KPI Dashboard

Displays:

- Active Customers
- Active Workers
- Booking Success Rate
- Revenue
- Pass Renewals

---

## Operational Analytics

Displays:

- Dispatch Success Rate
- Average Assignment Time
- Worker Utilization
- SLA Compliance

---

# Settings

## User Management

Displays:

- Admin Users
- Roles
- Permissions

Actions:

- Create User
- Disable User

---

## Role Management

Roles:

- SUPPORT
- OPERATIONS
- FINANCE
- ADMIN
- SUPER_ADMIN

---

# Audit Logs

Displays:

- User
- Action
- Entity
- Timestamp

Actions:

- View Details

---

# Empty States

## No Open Tickets

Message:

No active tickets.

---

## No Pending Assignments

Message:

All bookings assigned.

---

# Error States

## Failed Assignment

Message:

Unable to assign worker.

CTA:

Retry

---

## Payment Error

Message:

Unable to process payment information.

CTA:

Refresh

---

# Success States

## Worker Assigned

Message:

Worker successfully assigned.

---

## Refund Approved

Message:

Refund processed successfully.

---

# Accessibility

Support:

- Keyboard Navigation
- Screen Readers
- High Contrast

---

# Analytics Events

Track:

- Booking Viewed
- Worker Assigned
- Worker Suspended
- Refund Approved
- Ticket Closed
- Admin Login

---

# Outcome

Defines the complete operational experience for Habito Admin Portal and serves as the blueprint for operations, support, finance, and administration workflows.