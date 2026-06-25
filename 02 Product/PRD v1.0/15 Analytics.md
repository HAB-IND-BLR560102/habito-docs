## Document Status

## Draft

Version: 1.0

Owner: Product Team

Related Documents

- [[02 Event Catalog]]
- [[06 Customer Journey]]
- [[07 Pass Lifecycle]]
- [[08 Booking Lifecycle]]
- [[09 Worker Lifecycle]]

---

# Purpose

Defines all business metrics, events, dashboards, KPIs, funnels, and reporting standards for Habito.

Analytics serves as the source of truth for:

- Product Decisions
- Operational Decisions
- Financial Decisions
- Investor Reporting

---

# Analytics Principles

## Single Source Of Truth

All metrics must be generated from system events.

Manual calculations are not allowed.

---

## Event Driven Analytics

Every major action must generate an event.

Examples:

- PASS_PURCHASED
- BOOKING_CREATED
- WORKER_ASSIGNED
- BOOKING_COMPLETED

---

## Immutable Events

Events cannot be modified after creation.

Corrections require compensating events.

---

# North Star Metric

## Monthly Completed Bookings

Definition:

Number of successfully completed bookings within a calendar month.

Formula:

Completed Bookings Count

Why It Matters:

Represents real customer value delivered.

---

# Customer Metrics

## Total Customers

Definition:

Total registered customers.

Formula:

COUNT(Customer)

---

## New Customers

Definition:

Customers registered during selected period.

Formula:

New Registrations

---

## Active Customers

Definition:

Customers who completed at least one action in last 30 days.

Actions:

- Login
- Pass Purchase
- Booking Creation
- Support Interaction

---

## Repeat Customers

Definition:

Customers with more than one completed booking.

Formula:

Customers where completed bookings > 1

---

## Customer Retention Rate

Formula:

Returning Customers ÷ Previous Period Active Customers × 100

---

## Pass Activation Rate

Formula:

Activated Passes ÷ Purchased Passes × 100

Target:

> 70%

---

# Membership Metrics

## Passes Purchased

Formula:

Total Purchased Passes

---

## Active Passes

Formula:

Purchased Passes - Expired Passes

---

## Average Credits Consumed

Formula:

Credits Consumed ÷ Total Active Passes

---

## Pass Utilization Rate

Formula:

Consumed Credits ÷ Allocated Credits × 100

Target:

> 80%

---

## Pass Renewal Rate

Formula:

Renewed Customers ÷ Expired Customers × 100

Target:

> 25%

---

# Booking Metrics

## Bookings Created

Formula:

COUNT(BOOKING_CREATED)

---

## Completed Bookings

Formula:

COUNT(BOOKING_COMPLETED)

---

## Booking Success Rate

Formula:

Completed Bookings ÷ Created Bookings × 100

Target:

> 95%

---

## Booking Cancellation Rate

Formula:

Cancelled Bookings ÷ Created Bookings × 100

Target:

< 5%

---

## No Worker Available Rate

Formula:

NO_WORKER_AVAILABLE ÷ Created Bookings × 100

Target:

< 3%

---

# Dispatch Metrics

## Assignment Rate

Formula:

Assigned Bookings ÷ Created Bookings × 100

Target:

> 95%

---

## Assignment SLA

Formula:

Average Time:

Booking Created → Worker Assigned

Target:

< 5 Minutes

---

## Re-dispatch Rate

Formula:

Re-dispatched Bookings ÷ Assigned Bookings × 100

Target:

< 5%

---

# Worker Metrics

## Active Workers

Definition:

Workers completing at least one booking in last 30 days.

---

## Worker Utilization

Formula:

Completed Jobs ÷ Available Hours

---

## Acceptance Rate

Formula:

Accepted Jobs ÷ Offered Jobs × 100

Target:

> 90%

---

## Completion Rate

Formula:

Completed Jobs ÷ Accepted Jobs × 100

Target:

> 95%

---

## Average Worker Rating

Formula:

Average Rating Score

Target:

> 4.5

---

## No Show Rate

Formula:

Worker No Shows ÷ Assigned Bookings × 100

Target:

< 2%

---

# Support Metrics

## Tickets Created

Formula:

COUNT(TICKETS_CREATED)

---

## Resolution Rate

Formula:

Resolved Tickets ÷ Created Tickets × 100

---

## Average Resolution Time

Formula:

Ticket Closed Time - Ticket Created Time

---

## Escalation Rate

Formula:

Escalated Tickets ÷ Created Tickets × 100

---

# Financial Metrics

## Gross Revenue

Formula:

Total Successful Payments

---

## Refund Amount

Formula:

Sum Of Refunds

---

## Net Revenue

Formula:

Gross Revenue - Refunds

---

## Worker Payouts

Formula:

Total Worker Settlements

---

## Contribution Margin

Formula:

Revenue - Worker Payouts

---

# Marketplace Metrics

## Supply Availability

Formula:

Available Workers ÷ Active Workers

---

## Demand Fulfillment Rate

Formula:

Completed Bookings ÷ Booking Requests

---

## Cluster Performance

Metrics:

- Revenue
- Bookings
- Workers
- Ratings

per cluster.

---

# Product Funnel

## Customer Funnel

Install App

↓

OTP Verification

↓

Pass Purchase

↓

Pass Activation

↓

First Booking

↓

Completed Booking

↓

Repeat Booking

---

## Funnel Metrics

Measure conversion at every step.

---

# Founder Dashboard

Displays:

- Revenue Today
- Active Customers
- Active Workers
- Completed Bookings
- Pass Purchases
- Support Tickets
- Marketplace Health

---

# Operations Dashboard

Displays:

- Pending Assignments
- SLA Breaches
- Worker Availability
- No Worker Available Cases
- Re-dispatch Cases

---

# Finance Dashboard

Displays:

- Revenue
- Refunds
- Payouts
- Outstanding Settlements

---

# Event Tracking Requirements

Mandatory Event Attributes:

- Event Name
- Event ID
- Entity ID
- User ID
- Timestamp
- Metadata

---

# Reporting Frequency

Real-Time:

- Operations

Daily:

- Founder Dashboard

Weekly:

- Marketplace Review

Monthly:

- Investor Metrics

---

# Future Analytics

Not MVP

- Cohort Analysis
- LTV
- CAC
- Referral Analytics
- Demand Forecasting
- Worker Productivity Forecasting

---

# Outcome

Defines all business metrics, KPIs, dashboards, funnels, and reporting standards for Habito.