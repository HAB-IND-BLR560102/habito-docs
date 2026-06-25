## Document Status

Draft

Version: 1.0

Owner: Product Team

Related Documents

- [[14 Business Rules]]
- [[12 Worker App]]
- [[11 Customer App]]
- [[13 Admin Portal]]
- [[04 API Standards]]

---
# Purpose

Defines security, privacy, compliance, access control, fraud prevention, and audit requirements for the Habito platform.

This document acts as the source of truth for:

- Product
- Engineering
- Operations
- Security Reviews

---

# Security Principles

## Least Privilege

Users should only access data required for their role.

---

## Defense In Depth

Security must exist at:

- Device Layer
- Application Layer
- API Layer
- Database Layer
- Infrastructure Layer

---

## Secure By Default

All sensitive functionality must require authentication and authorization.

---

# Authentication

## Customer Authentication

Method:

OTP Login

Factor:

Mobile Number + OTP

---

## Worker Authentication

Method:

OTP Login

Factor:

Mobile Number + OTP

---

## Admin Authentication

Method:

Email + Password

Future:

MFA Required

---

# Session Security

## JWT Tokens

Used For:

- Customer App
- Worker App
- Admin Portal

---

## Token Expiry

Access Token:

15 Minutes

Refresh Token:

30 Days

---

## Logout

Logout must invalidate active session.

---

# Authorization

## Role Based Access Control

Roles:

- CUSTOMER
- WORKER
- SUPPORT
- OPERATIONS
- FINANCE
- ADMIN
- SUPER_ADMIN

---

## Access Enforcement

Authorization must be enforced at:

- API Layer
- Service Layer

Never frontend only.

---

# Customer Data Protection

## Personally Identifiable Information (PII)

Protected Data:

- Name
- Mobile Number
- Email
- Address


---

## Access Restrictions

Worker must not view:

- Customer Email
- Historical Bookings
- Payment Information

---

## Masking

Display masked information where appropriate.

Example:

98765XXXXX

---

# Worker Data Protection

Protected Data:

- Aadhaar
- PAN
- Address Proof

---

## Access Restrictions

Only authorized admin users may access worker documents.

---

# Payment Security

## Payment Gateway

Provider:

Razorpay

---

## Card Storage

Habito must never store:

- Card Numbers
- CVV
- Banking Credentials

---

## Payment Verification

All payment success events must be verified using gateway signatures.

---

# Fraud Prevention

## Customer Fraud Controls

Prevent:

- Multiple account abuse
- Excessive cancellations
- Refund abuse

---

## Worker Fraud Controls

Prevent:

- Fake GPS Check-In
- Fake GPS Check-Out
- Fake Job Completion
- Photo Reuse

---

## Future Controls

Not MVP:

- Device Fingerprinting
- GPS Spoof Detection
- Selfie Verification
- Face Match Verification

---

# Audit Logging

## Mandatory Audit Events

- Worker Suspension
- Worker Termination
- Refund Approval
- Credit Restoration
- Booking Cancellation
- Manual Assignment
- Admin Login

---

## Audit Record Fields

- User
- Role
- Action
- Entity
- Timestamp
- Metadata

---

# Data Encryption

## Data In Transit

Encryption:

TLS 1.2+

Mandatory

---

## Data At Rest

Encrypt:

- PII
- Documents
- Sensitive Configuration

---

# File Upload Security

Applicable To:

- Worker Documents
- Before Photos
- After Photos

---

## Validation

Must validate:

- File Type
- File Size
- Malware Scan (Future)

---

# API Security

All APIs must:

- Use HTTPS
- Validate JWT
- Validate Input
- Sanitize Payloads
- Rate Limit Requests

---

## Rate Limits

OTP Requests:

5 Per Hour

---

Public APIs:

100 Requests Per Minute

---

Admin APIs:

300 Requests Per Minute

---

# Privacy Requirements

## Consent

Users must agree to:

- Terms Of Service
- Privacy Policy
    

---

## Data Deletion

Future Capability:

Customer Account Deletion Request

---

# Security Monitoring

Monitor:

- Failed Login Attempts
- OTP Abuse
- Excessive Refund
- Worker Fraud Signals
- Suspicious Admin Activity

---

# Incident Response

Critical Security Events:

- Data Breach
- Unauthorized Access
- Payment Fraud
- Worker Identity Fraud

Must generate alerts immediately.

---

# Compliance

MVP Compliance Requirements:

- Indian IT Act Requirements
- Privacy Policy
- Terms Of Service

Future:

- ISO 27001
- SOC 2

---

# Security Metrics

Track:

- Failed Login Rate
- OTP Success Rate
- Fraud Cases
- Suspended Workers
- Refund Abuse Cases

---

# Future Security Enhancements

Not MVP

- MFA
- Device Fingerprinting
- Face Verification
- Behavioral Analytics
- Advanced Fraud Detection

---

# Outcome

Defines the security, privacy, fraud prevention, compliance, and audit requirements for the Habito platform.