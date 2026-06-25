## Document Status

Approved

Version: 2.0

Owner: CTO Office

Related Documents

- [[01 System Architecture]]
- [[02 Service Architecture]]
- [[04 API Standards]]
- [[04 Deployment Architecture]]

---

# Purpose

Defines the security architecture for Habito.

This document covers:

- Authentication
- Authorization
- Session Management
- Data Protection
- Secrets Management
- Fraud Prevention
- Auditability
- Compliance

---

# Security Philosophy

## Principle 1

Least Privilege

Users should only access resources required for their role.

---

## Principle 2

Defense In Depth

Security must exist at:

- Device Layer
- Application Layer
- API Layer
- Database Layer
- Infrastructure Layer

---

## Principle 3

Zero Trust

Every request must be authenticated and authorized.

Never trust client applications.

---

## Principle 4

Secure By Default

All sensitive endpoints require authentication.

All privileged actions require authorization.

---

# Authentication Architecture

## Customer Authentication

Method:

OTP Login

Provider:

MSG91

Flow:

```text
Mobile Number

↓

OTP Generation

↓

OTP Verification

↓

JWT Issued

↓

Refresh Token Issued
```

---

## Worker Authentication

Method:

OTP Login

Same flow as Customer.

---

## Admin Authentication

Method:

Email + Password

Mandatory:

- Strong Password Policy
- MFA
- Audit Logging

---

# Token Architecture

## Access Token

Type:

JWT

Expiry:

15 Minutes

Purpose:

API Authentication

---

## Refresh Token

Expiry:

30 Days

Stored In:

Database

Rotated On Every Refresh

---

## Refresh Token Rotation

Flow:

```text
Refresh Request

↓

Validate Current Token

↓

Invalidate Old Token

↓

Create New Token

↓

Return New Pair
```

Purpose:

Prevent Token Replay Attacks

---

## Token Revocation

Tokens must be revoked when:

- Logout
- Password Change
- Worker Suspension
- Admin Disablement
- Security Incident

---

# Session Architecture

## Session Storage

Table:

```text
sessions
```

Tracks:

- Device
- IP Address
- Last Activity
- Refresh Token

---

## Multi Device Support

Allowed:

Yes

Future:

Device Management Screen

---

# Authorization Architecture

## RBAC

Roles:

```text
CUSTOMER

WORKER

SUPPORT

OPERATIONS

FINANCE

ADMIN

SUPER_ADMIN
```

---

## Authorization Layers

Must be enforced in:

- Middleware
- Service Layer

Never UI only.

---

# API Security

## HTTPS

Mandatory

TLS 1.2+

---

## JWT Validation

Every protected endpoint validates:

- Signature
- Expiry
- User Status
- Session Status

---

## Input Validation

Validate:

- Type
- Length
- Format
- Enum Values

Reject Unknown Fields.

---

## Rate Limiting

OTP APIs

5 Requests Per Hour

---

Authentication APIs

30 Requests Per Hour

---

Public APIs

100 Requests Per Minute

---

Admin APIs

300 Requests Per Minute

---

# Data Protection

## PII

Protected Data:

- Name
- Mobile Number
- Email
- Address

---

## Worker Documents

Protected Data:

- Aadhaar
- PAN
- Address Proof
- Bank Details

---

## Encryption At Rest

Encrypt:

- PII
- Documents
- Secrets

Using:

AWS KMS

---

## Encryption In Transit

All communication:

TLS Only

---

# Secrets Management

Never Store:

- API Keys
- DB Passwords
- JWT Secrets
- Razorpay Secrets

Inside:

- Source Code
- Git Repository
- Docker Images

---

Store In:

AWS Secrets Manager

---

# File Security

## Storage

AWS S3

Private Buckets

---

## Access

Signed URLs

Expiry:

15 Minutes

---

## Validation

Validate:

- MIME Type
- File Size
- Allowed Extensions

---

Future:

Virus Scanning

---

# Audit Architecture

## Mandatory Audit Events

- Login
- Logout
- Refund Approval
- Credit Restoration
- Worker Suspension
- Worker Termination
- Admin Login
- Manual Dispatch
- Manual Refund

---

## Audit Log Structure

Fields:

```text
Audit ID
User ID
Role
Action
Entity
Entity ID
Timestamp
Metadata
IP Address
```

---

## Audit Retention

Minimum:

7 Years

---

# Fraud Prevention

## Customer Fraud

Monitor:

- Excessive Refund Requests
- Repeated Cancellations
- Multiple Accounts
- Payment Abuse

---

## Worker Fraud

Monitor:

- GPS Manipulation
- Fake Check-In
- Fake Check-Out
- Photo Reuse
- Excessive Rejections

---

## Admin Fraud

Monitor:

- Excessive Refund Approvals
- Suspicious Overrides
- Unusual Login Locations

---

# Threat Model

## Threat 1

OTP Abuse

Mitigation:

- Rate Limiting
- OTP Expiry
- Device Tracking

---

## Threat 2

JWT Theft

Mitigation:

- Short Expiry
- Rotation
- Revocation

---

## Threat 3

Privilege Escalation

Mitigation:

- RBAC
- Service Layer Checks

---

## Threat 4

Document Exposure

Mitigation:

- Private S3 Buckets
- Signed URLs

---

## Threat 5

Credential Leakage

Mitigation:

- Secrets Manager
- No Secrets In Code

---

# Infrastructure Security

## Public Access

Allowed:

- ALB
- CloudFront

---

## Private Access

Restricted:

- PostgreSQL
- Redis
- Internal Services

---

## Firewall Rules

Default:

Deny All

Allow Only Required Traffic

---

## AWS Security Groups

Dedicated Security Groups For:

- ALB
- ECS
- PostgreSQL
- Redis

---

# Monitoring

Monitor:

- Failed Logins
- OTP Abuse
- JWT Validation Failures
- Admin Activity
- Refund Activity
- Fraud Signals

---

# Incident Response

## P1

Critical

Examples:

- Data Breach
- Unauthorized Admin Access
- Payment Compromise

Response:

Immediate

---

## P2

High

Examples:

- Fraud Spike
- OTP Abuse

Response:

Within 1 Hour

---

# Compliance Roadmap

MVP:

- Privacy Policy
- Terms Of Service
- Indian IT Compliance

---

Future:

- ISO 27001
- SOC 2
- GDPR Readiness


---

# Security Architecture Decisions

ADR-010

JWT + Refresh Token Model

Status:

Accepted

---

ADR-011

Refresh Token Rotation

Status:

Accepted

---

ADR-012

RBAC Authorization

Status:

Accepted

---

ADR-013

AWS Secrets Manager

Status:

Accepted

---

ADR-014

S3 Signed URLs

Status:

Accepted

---

ADR-015

KMS Encryption

Status:

Accepted

---

# Outcome

Defines the complete security architecture for Habito, ensuring secure authentication, authorization, data protection, fraud prevention, auditability, and regulatory compliance while supporting future scale.