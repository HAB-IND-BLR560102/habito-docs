## Document Status

Approved

Version: 1.0

Owner: Operations Team

## Related Documents

- [[02 Product/07 Worker Lifecycle]]
- [[04 Design/03 Worker App UX]]
- [[05 Operations/02 Worker Verification SOP]]
- [[06 Decisions/ADR-008-Quality-Control-Framework]]

---

# Purpose

Defines the process for sourcing, screening, verifying, onboarding, training, and activating workers on the Habito platform.

This SOP ensures:

- Consistent worker quality
- Customer trust
- Operational reliability
- Regulatory compliance

---

# Scope

Applies to:

- Electricians
- Plumbers
- Carpenters
- Handymen
- Car Wash Professionals

---

# Worker Lifecycle

```text
Lead Generated
    ↓
Screening
    ↓
Document Collection
    ↓
Verification
    ↓
Training
    ↓
App Setup
    ↓
Activation
    ↓
Live Assignments
```

---

# Success Metrics

## Worker Activation Rate

Target: 80%

---

## Verification TAT

Target: < 24 Hours

---

## Training Completion Rate

Target: 95%

---

## First Booking Completion

Target: Within 7 Days

---

# Worker Sourcing Channels

## Channel 1: Referral Program

Source:

Existing Workers

---

## Channel 2: Local Contractor Networks

Source:

Area Contractors

---

## Channel 3: WhatsApp Campaigns

Source:

Community Groups

---

## Channel 4: Field Recruitment

Source:

Local Markets

---

## Channel 5: Social Media

Source:

- Facebook
- Instagram

---

# Stage 1: Lead Registration

## Information Collected

- Full Name
- Mobile Number
- Category
- Service Area
- Years Of Experience

Status:

```text
LEAD_CREATED
```

---

# Stage 2: Initial Screening

Conducted By:

Operations Executive

## Checklist

- Mobile Number Verified
- Service Category Confirmed
- Service Area Confirmed
- Availability Confirmed

## Outcome

- PASS
- REJECT

---

## Rejection Reasons

- Invalid Category
- No Experience
- Outside Service Area
- Duplicate Registration

---

# Stage 3: Document Collection

## Mandatory Documents

### Identity

- Aadhaar Card

### Address

- Aadhaar Card
- Utility Bill

### Financial

- PAN Card

### Banking

- Bank Account Details

### Photograph

- Passport Photo

Status:

```text
DOCUMENTS_SUBMITTED
```

---

# Stage 4: Verification

## Verification Types

### Identity Verification

Validate:

- Name
- Aadhaar Number

### Address Verification

Validate:

- Service Area

### Bank Verification

Validate:

- Account Holder Name
- IFSC Code

Status:

```text
VERIFICATION_PENDING
```

---

## Outcome

```text
VERIFIED
```

or

```text
REJECTED
```

---

## Rejection Reasons

- Invalid Documents 
- Mismatched Information
- Fraud Risk
- Duplicate Worker

---

# Stage 5: Worker Training

## Training Duration

30–60 Minutes

---

## Topics Covered

### Habito Overview

- Membership Model
- Customer Expectations

### Service Standards

- Punctuality
- Communication
- Professional Conduct

### Worker App Training

- Accept Assignment
- Check In
- Upload Photos
- Check Out

### Customer Handling

- Greeting
- Problem Assessment
- Completion Confirmation

### Escalation Process

- Support Contact
- Incident Reporting

Status:

```text
TRAINING_COMPLETED
```

---

# Stage 6: Worker App Setup

## Actions

- Install Worker App
- OTP Login
- Profile Setup
- Availability Setup

## Checklist

- Login Successful
- Profile Completed
- GPS Enabled
- Camera Permission Granted

Status:

```text
APP_READY
```

---

# Stage 7: Activation

## Activation Criteria

Worker must satisfy all:

- Documents Verified
- Training Completed
- App Setup Completed

Status:

```text
ACTIVE
```

---

# Post Activation Monitoring

Monitor First:

```text
5 Assignments
```

Track:

- Acceptance Rate
- Arrival Time
- Completion Rate
- Customer Rating

---

# Performance Standards

## Acceptance Rate

Minimum: 70%

---

## Completion Rate

Minimum: 95%

---

## Customer Rating

Minimum: 4.0

---

# Suspension Conditions

- Fraud
- Fake Documents
- Repeated No Shows
- Customer Abuse
- Policy Violations

Status:

```text
SUSPENDED
```

---

# Termination Conditions

- Identity Fraud
- Serious Misconduct
- Repeated Violations

Status:

```text
TERMINATED
```

---

# Operational SLAs

## Lead Contact

Within 2 Hours

---

## Verification

Within 24 Hours

---

## Training

Within 48 Hours

---

## Activation

Within 72 Hours

---

# Metrics Dashboard

Track:

- Leads Created
- Verification Rate
- Activation Rate
- First Booking Rate
- Worker Retention
- Average Rating

---

# Escalation Matrix

## Level 1

Operations Executive

---

## Level 2

Operations Manager

---

## Level 3

Founder / Admin

---

# Outcome

Defines the complete onboarding process for Habito workers from lead generation to activation, ensuring quality, compliance, and operational consistency.