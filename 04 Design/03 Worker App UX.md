## Document Status

Approved

Version: 1.0

Owner: Product Team

Related Documents

- Design System.md
    
- Dispatch Architecture.md
    
- Worker Lifecycle.md
    
- Navigation Architecture.md
    

---

# Purpose

Defines the complete worker experience for Habito.

This document serves as the source of truth for:

- Worker Flows
- Assignment Management
- Availability Management
- Earnings
- Profile Management
- Service Execution

---

# UX Principles

## Principle 1

Workers must understand their next action instantly.

---

## Principle 2

Assignment response must be frictionless.

---

## Principle 3

Job completion should take minimum taps.

---

## Principle 4

Earnings visibility should be transparent.

---

# Worker Journey

```text
Login
    ↓
Go Online
    ↓
Receive Assignment
    ↓
Accept Assignment
    ↓
Travel To Customer
    ↓
Check In
    ↓
Perform Service
    ↓
Upload Photos
    ↓
Check Out
    ↓
Receive Earnings
```

---

# Navigation Structure

Bottom Navigation

- Jobs
- Earning
- Profile

---

# Authentication

## Login Screen

Actions:

- Enter Mobile Number
- Request OTP

---

## OTP Verification

Actions:

- Enter OTP
- Verify

---

# Jobs

## Jobs Dashboard

Displays:

- Online Status
- Active Assignment
- Upcoming Jobs
- Completed Jobs

Actions:

- Go Online
- Go Offline

---

## Assignment Offer

Displays:

- Category
- Area
- Distance
- Expected Duration

Actions:

- Accept
- Reject

Timer:

60 Seconds

---

## Assignment Details

Displays:

- Customer Name
- Address
- Contact Information
- Booking Information

Actions:

- Navigate
- Check In

---

## Active Job Screen

Displays:

- Job Status
- Customer Details
- Notes

Actions:

- Upload Before Photo
- Check Out

---

# Check In

Requirements:

- GPS Validation

Actions:

- Capture Location
- Confirm Arrival

---

# Before Photos

Requirements:

Minimum 1 Photo

Maximum 5 Photos

Actions:

- Capture Photo
- Upload

---

# After Photos

Requirements:

Minimum 1 Photo

Maximum 5 Photos

Actions:

- Capture Photo
- Upload

---

# Check Out

Requirements:

- Before Photo Uploaded
- After Photo Uploaded

Actions:

- Complete Service

---

# Earnings

## Earnings Dashboard

Displays:

- Today's Earnings
- Weekly Earnings
- Monthly Earnings

Actions:

- View Transactions

---

## Earnings History

Displays:

- Date
- Booking
- Amount

---

# Profile

## Worker Profile

Displays:

- Name
- Category
- Rating
- Verification Status

Actions:

- Update Profile

---

## Documents

Displays:

- Aadhaar
- PAN
- Address Proof

Actions:

- Upload
- Replace

---

## Availability

Displays:

Current Status

Actions:

- Go Online
- Go Offline

---

# Notifications

Worker Receives:

- Assignment Offered
- Assignment Cancelled
- Payment Processed
- Profile Approved

---

# Empty States

## No Jobs

Message:

No assignments available.

---

## No Earnings

Message:

No earnings yet.

---

# Error States

## Assignment Expired

Message:

Assignment no longer available.

---

## Check In Failed

Message:

Unable to verify location.

---

## Upload Failed

Message:

Photo upload failed.

CTA:

Retry

---

# Success States

## Assignment Accepted

Message:

Assignment confirmed.

---

## Service Completed

Message:

Job completed successfully.

---

# Accessibility

Support:

- Large Text
- Voice Assistance
- High Contrast

---

# Analytics Events

Track:

- Online Enabled
- Online Disabled
- Assignment Offered
- Assignment Accepted
- Assignment Rejected
- Check In
- Check Out
- Earnings Viewed

---

# Outcome

Defines the complete worker experience from assignment acceptance through service completion and earnings management.