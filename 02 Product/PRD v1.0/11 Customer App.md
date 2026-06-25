## Document Status

Draft

Version: 1.0

Owner: Product Team

Related Documents

- [[06 Customer Journey]]
- [[07 Pass Lifecycle]]
- [[08 Booking Lifecycle]]
- [[05 Business Model]]
- [[00 Glossary]]

---

# Purpose

Defines all customer-facing functionality for the Habito mobile application.

This document serves as the source of truth for:

- Product
- Design
- Engineering
- QA
- Analytics

---

# MVP Objectives

Allow customers to:

- Purchase a Habito Pass
- Book home services
- Track bookings
- Manage credits
- Review workers
- Contact support

with minimum friction.

---

# User Roles

Supported Role:

- Customer

Not Supported:

- Worker
- Admin

---

# App Navigation

```text
Home

├── Services
├── Active Pass
├── Active Booking
├── Offers/Banners

Bookings

Profile

Support
```

---

# Authentication Module

## Objective

Allow customers to securely access Habito.

---

## Features

### OTP Login

Customer enters:

- Mobile Number

System:

- Sends OTP
- Verifies OTP

Success:

Customer logged in.

---

### Session Management

JWT based authentication.

Automatic login supported.

---

### Logout

Customer can logout.

Session invalidated.

---

# Home Module

## Objective

Enable service discovery and quick booking.

---

## Components

### Welcome Section

Displays:

- Customer Name

---

### Active Pass Card

Displays:

- Credits Remaining
- Expiry Date
- Pass Status

CTA:

View Details

---

### Service Categories

MVP Categories:

- Electrician
- Plumber
- Carpenter
- Handyman
- Car Wash

---

### Active Booking Widget

Displayed when:

Customer has active booking.

Shows:

- Booking Status
- ETA
- Worker Name

---

### Promotional Banners

Examples:

- Buy Another Pass
- Seasonal Campaigns

---

# Pass Module

## Objective

Allow customers to purchase and manage passes.

---

## Pass Listing

Displays:

Habito Pass

Price:

₹299

Includes:

- 3 Credits
- 30 Minutes Per Visit

---

## Purchase Flow

Customer

↓

Purchase Pass

↓

Razorpay Checkout

↓

Payment Success

↓

Pass Created

---

## Pass Details

Displays:

- Pass Status
- Credits Remaining
- Purchase Date
- Activation Date
- Expiry Date

---

## Pass History

Displays:

All historical passes.

---

# Booking Module

## Objective

Allow customers to book services.

---

## Booking Flow

Step 1

Select Category

---

Step 2

Select Service

---

Step 3

Select Address

---

Step 4

Select Slot

Options:

- ASAP
- Scheduled

---

Step 5

Confirm Booking

---

## Validation Rules

Must have:

- Active Pass
- Available Credits
- Serviceable Area

---

## Success State

Booking Created

Status:

PENDING_ASSIGNMENT

---

# Booking Tracking Module

## Objective

Provide booking visibility.

---

## States Supported

- Pending Assignment
- Assigned
- Worker En Route
- Worker Arrived
- In Progress
- Completed

---

## Display Information

Worker:

- Name
- Rating

Booking:

- Status
- ETA

---

# Booking History Module

## Objective

Allow customers to review past services.

---

## Displays

- Booking Date
- Service Category
- Worker Name
- Status

---

## Booking Details

Displays:

- Timeline
- Photos
- Credit Consumed

---

# Ratings & Reviews Module

## Objective

Capture customer satisfaction.

---

## Rating

Scale:

1–5 Stars

Required.

---

## Review

Optional Text.

---

## Submission Rules

One rating per booking.

---

# Address Module

## Objective

Manage service locations.

---

## Features

- Add Address
- Edit Address
- Delete Address
- Mark Default Address

---

## Address Fields

- Label
- Address Line 1
- Address Line 2
- Landmark
- Pincode
- Latitude
- Longitude

---

# Notifications Module

## Channels

- Push Notification
- SMS

---

## Events

- Pass Purchased
- Booking Created
- Worker Assigned
- Worker Arrived
- Booking Completed
- Pass Expiry Reminder

---

# Profile Module

## Displays

- Name
- Mobile Number
- Email

---

## Features

- Edit Profile
- View Pass History
- View Booking History
- Logout

---

# Support Module

## Objective

Provide customer assistance.

---

## Features

- Call Support
- WhatsApp Support
- Raise Ticket

---

## Ticket Categories

- Booking
- Worker
- Payment
- Quality
- Refund

---

# Error States

## Authentication

- Invalid OTP
- OTP Expired

---

## Booking

- No Credits Available
- No Worker Available
- Service Not Available

---

## Payment

- Payment Failed
- Payment Timeout

---

## Network

- No Internet
- Request Timeout

---

# Analytics Events

- CUSTOMER_REGISTERED
- PASS_PURCHASED
- PASS_VIEWED
- BOOKING_CREATED
- BOOKING_ASSIGNED
- BOOKING_COMPLETED
- RATING_SUBMITTED
- SUPPORT_CONTACTED

---

# Non Functional Requirements

App Launch Time:

< 3 Seconds

---

API Response Time:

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
5. Pass Details Screen
6. Purchase Pass Screen
7. Category Listing Screen
8. Service Listing Screen
9. Address Selection Screen
10. Slot Selection Screen
11. Booking Confirmation Screen
12. Booking Tracking Screen
13. Booking History Screen
14. Booking Details Screen
15. Rating Screen
16. Notifications Screen
17. Profile Screen
18. Support Screen

---

# Home Module Enhancements

## Quick Actions

Displays:

- Book Service
- View Active Booking
- Buy New Pass
- Contact Support

Objective:

Reduce booking friction and improve task completion speed.

---

## Credit Usage Widget

Displays:

- Credits Remaining
- Credits Used
- Expiry Date

Visual Progress Indicator:

3 Credits

███

2 Credits

██░

1 Credit

█░░

0 Credits

░░░

Purpose:

Provide immediate visibility into pass utilization.

---

## Membership Section

MVP:

Hidden

Future:

- Bronze Membership
- Silver Membership
- Gold Membership

Purpose:

Reserve space for future membership expansion without redesigning the Home experience.

---

# Booking Tracking Enhancements

## Timeline View

Customer should see:

Booking Created

↓

Worker Assigned

↓

Worker En Route

↓

Worker Arrived

↓

Service Started

↓

Service Completed

↓

Rating Pending

Purpose:

Provide transparency throughout the booking lifecycle.

---

# Pass Module Enhancements

## Pass Usage History

Displays:

- Date
- Booking ID
- Category
- Service
- Credit Consumed
- Remaining Balance

Purpose:

Allow customers to understand pass utilization and credit consumption history.

---

# Notifications Module Enhancements

## Notification Center

Stores notifications for:

90 Days

Categories:

- Booking
- Pass
- Payment
- Support

Capabilities:

- Mark As Read
- Mark All As Read
- Open Linked Resource

Examples:

- Booking Assigned
- Pass Expiring
- Payment Successful
- Support Ticket Updated

---

# Profile Module Enhancements

## My Account

Displays:

- Personal Information
    
- Saved Addresses
    
- Pass History
    
- Booking History
    
- Support Tickets
    
- Terms & Conditions
    
- Privacy Policy
    

---

# Additional Screens

Add the following screens to MVP:

19. Pass History Screen
    
20. Credit Usage History Screen
    
21. Support Ticket Details Screen
    

---

# Future Screens (Post MVP)

Not Included In MVP:

- Membership Dashboard
    
- Referral Program
    
- Wallet
    
- Coupons
    
- Community Partnerships
    
- Senior Assist Services
    

---

# Product Principle

Habito Home Screen should prioritize:

1. Active Pass
    
2. Credits Remaining
    
3. Active Booking
    
4. Quick Booking
    

over service discovery.

The customer should immediately understand:

- Do I have credits?
    
- Do I have an active booking?
    
- Can I book in one tap?
    

This supports Habito's membership-first business model.
# Outcome

Defines the complete MVP customer experience for the Habito mobile application and serves as the source of truth for design and engineering implementation.