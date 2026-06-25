## Document Status

Approved

Version: 1.0

Owner: Operations Team

## Related Documents

- [[05 Operations/02 Booking Fulfillment SOP]]
- [[05 Operations/03 Dispatch SOP]]
- [[05 Operations/04 Customer Support SOP]]
- [[05 Operations/05 Refund SOP]]
- [[05 Operations/06 Quality Assurance SOP]]
- [[05 Operations/08 Incident Management SOP]]

---

# Purpose

Defines the operational dashboards, KPIs, reports, alerts, and monitoring requirements for Habito.

This dashboard serves as the single source of truth for operational health.

---

# Objectives

Provide real-time visibility into:

- Customer Operations
- Worker Operations
- Dispatch Performance
- Support Performance
- Quality Performance
- Financial Performance

---

# Dashboard Users

## Operations Executive

Focus:

- Active Bookings
- Pending Assignments
- Incidents

---

## Operations Manager

Focus:

- SLA Performance
- Dispatch Metrics
- Worker Performance

---

## Support Team

Focus:

- Open Tickets
- Escalations
- Customer Satisfaction

---

## Finance Team

Focus:

- Revenue
- Refunds
- Settlements

---

## Founder

Focus:

- Business Health
- Growth Metrics
- Operational Risks

---

# Dashboard Structure

```text
Operations Dashboard
│
├── Executive Summary
├── Bookings
├── Dispatch
├── Workers
├── Support
├── Quality
├── Finance
├── Incidents
└── SLA Monitoring
```

---

# Executive Summary

## Today's Metrics

Display:

- Total Bookings
- Completed Bookings
- Active Workers
- Revenue
- Open Tickets
- Active Incidents

---

## Business Health Score

Formula:

```text
Bookings
+
SLA Compliance
+
Customer Satisfaction
+
Quality Score

=
Health Score
```

Range:

```text
0 - 100
```

---

# Booking Dashboard

## KPIs

Track:

- Bookings Created
- Bookings Assigned
- Bookings Completed
- Bookings Cancelled
- No Worker Available

---

## Completion Rate

Formula:

```text
Completed Bookings
/
Total Bookings
```

Target:

```text
95%
```

---

## Cancellation Rate

Formula:

```text
Cancelled Bookings
/
Total Bookings
```

Target:

```text
< 5%
```

---

# Dispatch Dashboard

## KPIs

Track:

- Assignment Success Rate
- Average Assignment Time
- Manual Dispatch Count
- Dispatch Failures
- No Worker Available %

---

## Assignment Success Rate

Target:

```text
90%
```

---

## Average Assignment Time

Target:

```text
< 5 Minutes
```

---

## Worker Availability

Display:

- Online Workers
- Busy Workers
- Offline Workers

---

# Worker Dashboard

## KPIs

Track:

- Active Workers
- Online Workers
- New Workers
- Suspended Workers
- Verification Pending

---

## Worker Performance

Display:

- Acceptance Rate
- Completion Rate
- Quality Score
- Customer Rating

---

## Top Workers

Display:

Top 10 Workers By:

- Rating
- Completion Rate
- Earnings

---

# Support Dashboard

## KPIs

Track:

- Open Tickets
- Closed Tickets
- Escalated Tickets
- SLA Breaches

---

## First Response Time

Target:

```text
< 30 Minutes
```

---

## Average Resolution Time

Target:

```text
< 24 Hours
```

---

## Customer Satisfaction

Target:

```text
4.5+
```

---

# Quality Dashboard

## KPIs

Track:

- Average Rating
- Complaint Rate
- Audit Pass Rate
- Quality Score

---

## Worker Quality Distribution

Display:

- Excellent
- Good
- Watchlist
- Critical

---

## Complaint Categories

Display:

- Service Quality
- Worker Behavior
- Timeliness
- Payment Issues

---

# Finance Dashboard

## KPIs

Track:

- Revenue
- Pass Sales
- Refund Amount
- Settlement Amount

---

## Revenue Metrics

Display:

- Daily Revenue
- Weekly Revenue
- Monthly Revenue

---

## Refund Metrics

Display:

- Refund Requests
- Refund Approval Rate
- Refund Value

---

# Incident Dashboard

## KPIs

Track:

- Open Incidents
- Critical Incidents
- Resolved Incidents
- Repeat Incidents

---

## Incident Categories

Display:

- Safety
- Fraud
- Property Damage
- Technical
- Financial

---

# SLA Dashboard

## Booking SLA

Target:

```text
Assignment < 5 Minutes
```

---

## Arrival SLA

Target:

```text
Arrival < 60 Minutes
```

---

## Support SLA

Target:

```text
Response < 30 Minutes
```

---

## Incident SLA

Target:

```text
Resolution < 24 Hours
```

---

# Real-Time Alerts

## Critical Alerts

Examples:

- Dispatch Failure Spike
- Platform Outage
- Fraud Detection
- Worker Safety Incident

---

## High Alerts

Examples:

- SLA Breach
- Worker Shortage
- Ticket Backlog

---

# Daily Reports

Generate:

- Operations Summary
- Revenue Summary
- Worker Summary
- Incident Summary

Schedule:

```text
09:00 AM
```

---

# Weekly Reports

Generate:

- Growth Metrics
- SLA Trends
- Quality Trends
- Worker Performance

Schedule:

```text
Monday 09:00 AM
```

---

# Monthly Reports

Generate:

- Business Performance
- Revenue Analysis
- Customer Retention
- Operational Efficiency

Schedule:

```text
1st Of Every Month
```

---

# Dashboard Filters

Support:

- Date Range
- City
- Service Category
- Worker
- Customer
- Status

---

# Data Refresh Frequency

## Real-Time

- Bookings
- Dispatch
- Incidents

Refresh:

```text
< 10 Seconds
```

---

## Near Real-Time

- Support
- Worker Status

Refresh:

```text
1 Minute
```

---

## Daily

- Finance
- Reports

Refresh:

```text
24 Hours
```

---

# Dashboard Access Control

## Operations Executive

Access:

Operations Data Only

---

## Operations Manager

Access:

Operations + Reports

---

## Founder

Access:

All Data

---

## Finance Team

Access:

Finance Modules Only

---

# Metrics Targets

## Booking Completion Rate

Target:

```text
95%
```

---

## Assignment Success Rate

Target:

```text
90%
```

---

## Customer Rating

Target:

```text
4.5+
```

---

## CSAT

Target:

```text
4.5+
```

---

## SLA Compliance

Target:

```text
95%
```

---

# Future Enhancements

Phase 2:

- AI Forecasting
- Demand Prediction
- Worker Supply Prediction
- Automated Incident Detection
- Automated Operational Insights

---

# Outcome

Defines the operational monitoring framework for Habito, providing real-time visibility into business performance, service quality, operational health, and customer experience.