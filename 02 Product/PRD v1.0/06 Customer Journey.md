## Document Status

Draft

Version: 1.0

Owner: Product Team

Related Documents:

- [[01 Product Vision]]
- [[02 Product Objectives]]
- [[05 Business Model]]
- [[Service Catalog]]
- [[ADR-003-Business-Model]]

---

# Purpose

This document defines the complete end-to-end customer experience within Habito.

The customer journey serves as the foundation for:

- Customer App
- Pass Lifecycle
- Booking Lifecycle
- Notifications
- Analytics
- Support Workflows

---

# Journey Overview

The ideal customer journey is:

Discover Habito

↓

Install App

↓

Login

↓

Purchase Pass

↓

Book Service

↓

Worker Assigned

↓

Service Completed

↓

Rate Worker

↓

Purchase Next Pass

---

# Journey 1: New Customer

## Goal

Purchase first Habito Pass and complete first service booking.

---

## Step 1

Customer discovers Habito.

Sources:

- Apartment Community
- Referral
- Social Media
- Local Marketing
- Resident Welfare Association

---

## Step 2

Customer installs app.

Success Criteria:

App installed successfully.

---

## Step 3

Customer Login

Action:

Enter Mobile Number

↓

Receive OTP

↓

Verify OTP

↓

Account Created

---

## System Response

Create Customer Profile

Create Session

Login Successful

---

# Journey 2: Pass Purchase

## Goal

Purchase Habito Pass.

---

## Customer Action

View Habito Pass

↓

Review Benefits

↓

Click Purchase

---

## System Response

Launch Razorpay Checkout

---

## Payment Success

Pass Created

Status:

Purchased

Credits:

3

Activation:

Pending

---

## Payment Failure

Customer remains logged in

Pass not created

Retry allowed

---

# Journey 3: First Booking

## Goal

Use Pass for first service.

---

## Customer Action

Select Category

Examples:

- Electrician
- Plumber
- Carpenter
- Handyman
- Car Wash

---

Select Service

---

Select Address

---

Select Slot

ASAP

OR

Scheduled

---

Confirm Booking

---

## System Validation

Verify:

- Active Pass Exists
- Credits Available
- Service Category Eligible

---

## Booking Created

Status:

Pending Assignment

---

# Journey 4: Worker Assignment

## Goal

Assign suitable worker.

---

## System Action

Dispatch Engine Searches:

- Matching Category
- Availability
- Distance
- Rating

---

## Success

Worker Assigned

Customer Notified

---

Customer Sees:

- Worker Name
- Worker Rating
- ETA

---

## Failure

No Worker Available

Customer Notified

Credit Preserved

Support Alert Generated

---

# Journey 5: Service Delivery

## Goal

Successfully complete service.

---

## Worker Arrives

Customer Receives:

Worker Arrived Notification

---

## Worker Actions

GPS Check-In

Before Photo

Service Execution

After Photo

GPS Check-Out

---

## Customer Experience

Service Completed

Issue Resolved

---

# Journey 6: Completion

## Goal

Close booking.

---

## System Validation

Verify:

- GPS Check-In
- GPS Check-Out
- Before Photo
- After Photo

---

## Booking Status

Completed

---

## Credit Consumption

1 Credit Deducted

---

## Pass Updated

Remaining Credits Updated

---

# Journey 7: Rating & Review

## Goal

Capture customer feedback.

---

## Customer Action

Rate Worker

1-5 Stars

Optional Review

---

## System Action

Worker Rating Updated

Analytics Updated

---

## Auto Close

If no rating received:

24 Hours

↓

Booking Closed

---

# Journey 8: Repeat Usage

## Goal

Encourage ongoing usage.

---

## Customer Opens App

View:

- Remaining Credits
- Booking History
- Expiry Date

---

## Customer Books Again

Same flow repeated.

---

# Journey 9: Pass Renewal

## Trigger

Credits Remaining:

1

OR

Pass Near Expiry

---

## Customer Notification

Reminder Sent

---

## Customer Action

Purchase New Pass

---

## System Response

New Pass Created

---

# Journey 10: Support Journey

## Trigger

Customer Experiences Issue

Examples:

- Worker Late
- Worker No Show
- Service Quality Issue
- Payment Issue

---

## Customer Action

Contact Support

Via:

- WhatsApp
- Phone

---

## Support Resolution

Issue Reviewed

↓

Resolved

↓

Customer Updated

---

# Journey 11: Failed Booking Journey

## Scenario

No Worker Available

---

## System Response

Booking Cancelled

Credit Preserved

Customer Notified

Support Alert Generated

---

## Customer Options

Book Different Slot

OR

Contact Support

---

# Customer Success Definition

A customer should be able to:

- Register in under 2 minutes
- Purchase Pass in under 2 minutes
- Book service in under 60 seconds
- Receive worker within SLA
- Resolve issue successfully
- Rebook confidently

---

# Analytics Events

Track:

CUSTOMER_REGISTERED

PASS_PURCHASED

PASS_ACTIVATED

BOOKING_CREATED

WORKER_ASSIGNED

BOOKING_COMPLETED

RATING_SUBMITTED

PASS_RENEWED

SUPPORT_CONTACTED

---

# Outcome

This document defines the complete customer journey across the Habito platform and serves as the foundation for all customer-facing experiences.