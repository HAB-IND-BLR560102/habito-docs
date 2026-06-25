## Document Status

Approved

Version: 1.0

Owner: Product Team

Related Documents

- [[05 Operations/02 Booking Fulfillment SOP]]  
- [[05 Operations/03 Dispatch SOP]]  
- [[04 Design/02 Customer App UX]]  
- [[04 Design/04 Admin Portal UX]]  
- [[06 Decisions/ADR-007 Customer Support & SLA]]

---

# Purpose

Defines the complete customer experience for Habito.

This document serves as the source of truth for:

- Screen Inventory
- User Flows
- Navigation
- Empty States
- Error States
- Success States

---

# UX Principles

## Principle 1

Book a service in less than 60 seconds.

---

## Principle 2

Always show pass status.

---

## Principle 3

Reduce customer anxiety.

Users should always know:

- What happened
- What happens next
- When service will arrive

---

## Principle 4

Minimize support dependency.

---

# User Journey

```text
Install App
    ↓
OTP Login
    ↓
Add Address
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
Renew Pass
```

---

# Navigation Structure

Bottom Navigation:

```text
Home

Bookings

Support

Profile
```

---

# Screen Inventory

## Authentication

### Splash Screen

Purpose:

Brand loading screen.

Actions:

- Auto Navigate

---

### Login Screen

Purpose:

Mobile Number Entry

Actions:

- Enter Mobile Number
- Continue

---

### OTP Verification Screen

Purpose:

Authenticate User

Actions:

- Enter OTP
- Resend OTP

---

# Home

## Home Dashboard

Purpose:

Primary customer dashboard.

Displays:

- Active Pass
- Remaining Credits
- Service Categories
- Upcoming Booking
- Recent Activity

Actions:

- Book Service
- Buy Pass
- View Bookings

---

## Pass Details Screen

Displays:

- Pass Status
- Credits Remaining
- Expiry Date
- Usage History

Actions:

- Book Service    

---

# Booking Flow

## Service Category Selection

Categories:

- Electrician    
- Plumber
- Carpenter
- Handyman
- Car Wash

Actions:

- Select Category

---

## Address Selection

Displays:

- Saved Addresses    

Actions:

- Select Address
- Add New Address

---

## Schedule Booking

Displays:

- Available Dates
- Available Time Slots

Actions:

- Select Slot
- Continue

---

## Booking Review

Displays:

- Category    
- Address
- Date
- Credit Consumption

Actions:

- Confirm Booking

---

## Booking Confirmation

Displays:

- Booking ID
- Status
- Next Steps

Actions:

- View Booking

---

# Booking Management

## Booking List

Tabs:

- Upcoming
- Completed
- Cancelled

Actions:

- View Booking

---

## Booking Details

Displays:

- Booking Status
- Worker Information
- Timeline
- Before/After Photos

Actions:

- Cancel Booking
- Contact Support

---

# Ratings

## Rating Screen

Displayed After:

Booking Completion

Actions:

- Rate 1–5
- Write Review
- Submit

---

# Pass Purchase

## Pass Landing Page

Displays:

- Benefits
- Credits
- Pricing

Actions:

- Buy Pass

---

## Payment Screen

Displays:

- Amount
- Payment Method

Actions:

- Complete Payment

---

## Pass Purchase Success

Displays:

- Success Message
- Pass Details

Actions:

- Book First Service

---

# Support

## Support Home

Displays:

- Existing Tickets
- FAQs

Actions:

- Create Ticket

---

## Create Ticket

Fields:

- Booking
- Subject
- Description

Actions:

- Submit

---

## Ticket Details

Displays:

- Status
- Conversation

Actions:

- Reply

---

# Profile

## Profile Screen

Displays:

- Name
- Mobile
- Email

Actions:

- Edit Profile

---

## Address Management

Displays:

- Saved Addresses

Actions:

- Add Address
- Edit Address
- Delete Address

---

# Notifications

## Notification Center

Displays:

- Booking Updates
- Pass Updates
- Support Updates

Actions:

- Open Notification

---

# Empty States

## No Active Pass

Message:

No active membership found.

CTA:

Buy Pass

---

## No Bookings

Message:

Book your first service.

CTA:

Book Now

---

## No Tickets

Message:

No support requests found.

CTA:

Create Ticket

---

# Error States

## Payment Failed

Message:

Payment could not be completed.

CTA:

Retry Payment

---

## Booking Failed

Message:

Unable to create booking.

CTA:

Try Again

---

## Network Error

Message:

Unable to connect.

CTA:

Retry

---

# Success States

## Booking Created

Message:

Booking successfully created.

CTA:

View Booking

---

## Pass Purchased

Message:

Membership activated.

CTA:

Book Service

---

## Ticket Created

Message:

Support request submitted.

CTA:

View Ticket

---

# Accessibility

Support:

- Screen Readers
- Dynamic Text
- High Contrast

---

# Analytics Events

Track:

- App Open
- Pass Viewed
- Pass Purchased
- Booking Started
- Booking Completed
- Rating Submitted
- Ticket Created

---

# Future Enhancements

Phase 2:

- Referral Program
- Coupons
- Wallet
- Membership Upgrades

---

# Outcome

Defines the complete customer application experience from onboarding to membership renewal and serves as the blueprint for Figma, React Native development, and QA testing.