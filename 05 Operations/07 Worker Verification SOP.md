## Document Status

Approved

Version: 1.0

Owner: Operations Team

## Related Documents

- [[05 Operations/01 Worker Onboarding SOP]]
- [[02 Product/07 Worker Lifecycle]]
- [[04 Design/03 Worker App UX]]
- [[06 Decisions/ADR-008 Quality Control Framework]]

---

# Purpose

Defines the process for verifying worker identity, address, banking information, and eligibility before activation on the Habito platform.

This SOP ensures:

- Customer Safety
- Fraud Prevention
- Regulatory Compliance
- Service Quality

---

# Scope

Applies To:

- Electricians
- Plumbers
- Carpenters
- Handymen
- Car Wash Professionals

---

# Verification Objectives

Every worker must be:

- Real
- Reachable
- Serviceable
- Trustworthy
- Payment Eligible

---

# Verification Workflow

```text
Documents Submitted
        ↓
Identity Verification
        ↓
Address Verification
        ↓
Bank Verification
        ↓
Duplicate Check
        ↓
Manual Review
        ↓
Approved / Rejected
```

---

# Verification Statuses

```text
PENDING

UNDER_REVIEW

VERIFIED

REJECTED

SUSPENDED
```

---

# Required Documents

## Identity Proof

Mandatory:

- Aadhaar Card

---

## Financial Proof

Mandatory:

- PAN Card

---

## Bank Proof

Mandatory:

- Cancelled Cheque

or

- Bank Passbook

---

## Photograph

Mandatory:

- Recent Passport Photo

---

# Identity Verification

## Verification Checks

Validate:

- Full Name
- Aadhaar Number
- Date Of Birth

---

## Validation Rules

Worker Name must match:

- Aadhaar
- PAN
- Bank Account

---

## Failure Conditions

- Blurry Document
- Tampered Document
- Name Mismatch
- Invalid Aadhaar

---

# Address Verification

## Verify

- Service Area
- City
- Pincode

---

## Acceptable Documents

- Aadhaar
- Utility Bill
- Rental Agreement

---

## Validation Rules

Worker must operate within supported city.

---

# PAN Verification

## Verify

- PAN Number
- Name Match

---

Purpose:

- Tax Compliance
- Payment Processing

---

# Bank Verification

## Verify

- Account Number
- IFSC
- Account Holder Name

---

## Validation Rules

Bank Account Holder Name must match worker identity.

---

## Failure Conditions

- Name Mismatch
- Invalid IFSC
- Invalid Account Number

---

# Duplicate Worker Detection

Check:

- Mobile Number
- Aadhaar Number
- PAN Number
- Bank Account

---

## Duplicate Found

Status:

```text
MANUAL_REVIEW_REQUIRED
```

---

# Fraud Detection Rules

Flag Worker If:

- Same Aadhaar Used Multiple Times
- Same PAN Used Multiple Times
- Multiple Accounts From Same Identity
- Suspicious Document Alterations

---

# Manual Review Process

Performed By:

Operations Manager

---

## Review Checklist

- Documents Valid
- Identity Consistent
- Service Area Eligible
- No Fraud Indicators

---

Outcome:

- Approve
- Reject
- Escalate

---

# Approval Criteria

Worker must satisfy:

- Identity Verified
- Address Verified
- PAN Verified
- Bank Verified
- No Duplicate Records
- No Fraud Flags

---

Status:

```text
VERIFIED
```

---

# Rejection Reasons

## Identity Issues

- Invalid Aadhaar
- Name Mismatch

---

## Financial Issues

- Invalid PAN
- Bank Verification Failed

---

## Fraud Risk

- Duplicate Identity
- Suspicious Documents

---

Status:

```text
REJECTED
```

---

# Reverification Triggers

Require Fresh Verification When:

- Name Changed
- Bank Account Changed
- Address Changed
- Fraud Report Received

---

# Audit Requirements

Store:

- Verification Timestamp
- Reviewer
- Documents Submitted
- Decision
- Notes

Retention:

7 Years

---

# Verification SLA

## Document Review

Within 12 Hours

---

## Verification Completion

Within 24 Hours

---

## Escalated Cases

Within 48 Hours

---

# Metrics Dashboard

Track:

- Verification Requests
- Approval Rate
- Rejection Rate
- Fraud Detection Rate
- Verification TAT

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

Defines the complete worker verification process for Habito, ensuring only verified, trustworthy, and compliant workers are activated on the platform.