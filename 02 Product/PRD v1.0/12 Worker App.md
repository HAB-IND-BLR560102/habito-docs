## Document Status

Draft

Version: 1.0

Owner: Operations Team

Related Documents

- [[09 Worker Lifecycle]]
- [[08 Booking Lifecycle]]
- [[10 Dispatch Lifecycle]]
- [[Service Catalog]]
- [[00 Glossary]]

---

# Purpose

Defines all worker-facing functionality for the Habito Worker Application.

This document serves as the source of truth for:

- Product
- Operations
- Engineering
- QA
- Analytics

---

# MVP Objectives

Enable workers to:

- Receive jobs
- Accept jobs
- Navigate to customers
- Complete jobs
- Submit proof of work
- Track earnings
- Contact support

---

# Supported Worker Categories

- Electrician
- Plumber
- Carpenter
- Handyman
- Car Wash

---

# App Navigation

```text
Home

├── Availability
├── Active Job
├── Earnings

Jobs

Earnings

Profile

Support
```

---

# Authentication Module

## Objective

Secure worker access.

---

## Login

Worker enters:

- Mobile Number
    

System:

- OTP Verification
    

Success:

Worker Logged In

---

## Session Management

JWT Based Authentication

Persistent Login Supported

---

## Logout

Allowed Anytime

---

# Home Module

## Objective

Provide operational visibility.

---

## Components

### Availability Toggle

States:

- Available
    
- Offline
    

Only Available workers receive jobs.

---

### Active Job Card

Displayed when worker has active booking.

Shows:

- Customer Name
    
- Service Category
    
- Booking Status
    
- ETA
    

---

### Today's Earnings

Displays:

- Today's Earnings
    
- Completed Jobs
    
- Incentives (Future)
    

---

### Performance Summary

Displays:

- Rating
    
- Acceptance Rate
    
- Completion Rate
    

---

# Availability Module

## Objective

Allow worker to control dispatch participation.

---

## States

AVAILABLE

OFFLINE

ON_JOB

PAUSED

---

## Rules

AVAILABLE:

Eligible for assignments.

---

OFFLINE:

No assignments.

---

ON_JOB:

Automatically set during active booking.

---

PAUSED:

Temporary break.

---

# Job Assignment Module

## Objective

Receive and respond to jobs.

---

## Incoming Job Request

Displays:

- Customer Area
    
- Category
    
- Service
    
- Distance
    
- Estimated Earnings
    

---

## Response Window

60 Seconds

---

## Actions

Accept

Reject

---

## Timeout

Automatically treated as rejection.

---

# Active Job Module

## Objective

Execute service successfully.

---

## Job Details

Displays:

- Customer Name
    
- Customer Address
    
- Phone Number
    
- Service Requested
    
- Notes
    

---

## Navigation

Open Google Maps

---

## Status Flow

Assigned

↓

En Route

↓

Arrived

↓

In Progress

↓

Completed

---

# Check-In Module

## Objective

Validate worker presence.

---

## Requirements

GPS Validation Required

Worker must be within:

100 Meters

of customer location.

---

## Actions

GPS Check-In

Upload Before Photo

---

## Validation

Completion blocked if missing.

---

# Service Execution Module

## Before Service

Upload Before Photo

Mandatory

---

## During Service

Worker performs service.

---

## After Service

Upload After Photo

Mandatory

---

# Check-Out Module

## Objective

Validate service completion.

---

## Requirements

GPS Check-Out

After Photo Uploaded

---

## Completion

Booking Status:

COMPLETED

---

# Earnings Module

## Objective

Provide income transparency.

---

## Displays

Today's Earnings

Weekly Earnings

Monthly Earnings

---

## Booking Earnings

Displays:

- Booking ID
    
- Date
    
- Amount
    

---

## Payout History

Displays:

- Payout Date
    
- Amount
    
- Status
    

---

# Ratings Module

## Objective

Provide performance visibility.

---

## Displays

Current Rating

Total Reviews

Review History

---

## Performance Metrics

Acceptance Rate

Completion Rate

No Show Rate

---

# Support Module

## Features

Call Support

WhatsApp Support

Raise Issue

---

## Categories

Booking Issue

Customer Issue

Payment Issue

Technical Issue

---

# Profile Module

## Displays

- Name
    
- Mobile Number
    
- Skills
    
- Cluster
    
- Verification Status
    

---

## Documents

- Aadhaar
    
- PAN
    
- Address Proof
    

View Only

---

# Notifications Module

## Events

Job Assigned

Job Cancelled

Payout Processed

Account Suspended

Performance Alert

---

## Channels

Push Notifications

SMS (Critical Events)

---

# Error States

## Authentication

Invalid OTP

OTP Expired

---

## Assignment

Job Already Assigned

Assignment Expired

---

## GPS

Location Permission Denied

GPS Validation Failed

---

## Upload

Photo Upload Failed

Network Error

---

## Payment

Payout Delayed

Payout Failed

---

# Analytics Events

WORKER_LOGGED_IN

WORKER_AVAILABLE

WORKER_ASSIGNED

WORKER_ACCEPTED

WORKER_REJECTED

WORKER_CHECKED_IN

WORKER_CHECKED_OUT

WORKER_COMPLETED_JOB

WORKER_VIEWED_EARNINGS

WORKER_CONTACTED_SUPPORT

---

# Non Functional Requirements

App Launch Time:

< 3 Seconds

---

Assignment Notification Delay:

< 5 Seconds

---

GPS Validation Response:

< 2 Seconds

---

Crash Free Rate:

> 99.5%

---

# MVP Screens

1. Splash Screen
2. Login Screen
3. OTP Verification Screen
4. Home Screen
5. Availability Screen
6. Incoming Job Screen
7. Job Details Screen
8. Navigation Screen
9. Check-In Screen
10. Before Photo Upload Screen
11. In Progress Screen
12. After Photo Upload Screen
13. Check-Out Screen
14. Earnings Dashboard Screen
15. Payout History Screen
16. Ratings Screen
17. Profile Screen
18. Notifications Screen
19. Support Screen

---
# Worker Trust & Compliance Enhancements

---

# GPS Validation Module

## Objective

Prevent fake check-ins and fraudulent job completion.

---

## Check-In Rules

Worker must:

- Grant location permission    
- Be within 100 meters of customer location
- Have GPS enabled

Validation Required Before:

- Check-In
- Check-Out

---

## Failure States

- GPS Disabled
- Location Permission Denied
- Location Accuracy Too Low
- Outside Allowed Radius

Completion blocked until resolved.

---

# Photo Verification Module

## Objective

Capture proof of work.

---

## Before Photo

Mandatory

Required before service begins.

---

## After Photo

Mandatory

Required before service completion.

---

## Validation Rules

Photo must:

- Be captured from camera
- Not selected from gallery
- Include timestamp metadata
- Include GPS metadata (future)

---

## Failure States

- Upload Failed
- Invalid Image
- Corrupted Image

Completion blocked.

---

# Worker Performance Dashboard

## Objective

Provide operational transparency.

---

## Metrics

Displays:

- Acceptance Rate
- Completion Rate
- Customer Rating
- Total Jobs
- Monthly Earnings

---

## Performance Alerts

Examples:

- Acceptance Rate Below Target
- Rating Drop Alert
- Excessive Cancellations

---

# Compliance Module

## Objective

Help workers maintain account health.

---

## Displays

Verification Status

- Aadhaar Verified
- PAN Verified
- Training Completed

---

## Account Health Status

GOOD

WARNING

REVIEW_REQUIRED

SUSPENDED

---

# Suspension Alerts

Worker should be notified when:

- Account Suspended
- Account Under Review
- Documents Expired
- Performance Threshold Breached

---

# Future Fraud Prevention

Not MVP

Future Capabilities:

- GPS Spoof Detection
- Jailbreak / Root Detection
- Face Verification
- Selfie Verification
- Device Fingerprinting
- AI Photo Validation

---

# Additional Analytics Events

WORKER_GPS_CHECKIN_FAILED

WORKER_GPS_CHECKOUT_FAILED

WORKER_BEFORE_PHOTO_UPLOADED

WORKER_AFTER_PHOTO_UPLOADED

WORKER_PERFORMANCE_ALERT_VIEWED

WORKER_ACCOUNT_WARNING_RECEIVED
# Outcome

Defines the complete MVP worker experience and serves as the source of truth for worker-side product development.