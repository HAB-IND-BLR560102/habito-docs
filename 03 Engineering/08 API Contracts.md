## Document Status

Approved

Version: 1.0

Owner: CTO Office

Related Documents

- API Standards.md
    
- Service Architecture.md
    
- Data Dictionary.md
    
- Security Architecture.md
    

---

# Purpose

Defines all API contracts used by Habito.

This document is the source of truth for:

- Request Models
- Response Models
- Authentication
- Error Handling
- Pagination
- API Versioning

---

# API Standards

## Base URL

Production:

```text
https://api.habito.in/api/v1
```

---

## Content Type

```http
Content-Type: application/json
```

---

## Authentication

Protected APIs require:

```http
Authorization: Bearer <access_token>
```

---

# Standard Response Format

## Success Response

```json
{
  "success": true,
  "data": {},
  "meta": {}
}
```

---

## Error Response

```json
{
  "success": false,
  "error": {
    "code": "BOOKING_NOT_FOUND",
    "message": "Booking not found"
  }
}
```

---

# Pagination Standard

Request:

```http
?page=1&page_size=20
```

---

Response:

```json
{
  "success": true,
  "data": [],
  "meta": {
    "page": 1,
    "page_size": 20,
    "total_records": 100,
    "total_pages": 5
  }
}
```

---

# Authentication APIs

## Send OTP

POST

```http
/auth/send-otp
```

Request:

```json
{
  "mobile_number": "+919876543210"
}
```

Response:

```json
{
  "success": true
}
```

---

## Verify OTP

POST

```http
/auth/verify-otp
```

Request:

```json
{
  "mobile_number": "+919876543210",
  "otp": "123456"
}
```

Response:

```json
{
  "success": true,
  "data": {
    "access_token": "...",
    "refresh_token": "...",
    "expires_in": 900
  }
}
```

---

## Refresh Token

POST

```http
/auth/refresh
```

Request:

```json
{
  "refresh_token": "..."
}
```

---

## Logout

POST

```http
/auth/logout
```

---

# Customer APIs

## Get Profile

GET

```http
/customers/me
```

---

## Update Profile

PATCH

```http
/customers/me
```

Request:

```json
{
  "full_name": "Pratham Wanmode",
  "email": "user@email.com"
}
```

---

# Address APIs

## Create Address

POST

```http
/addresses
```

Request:

```json
{
  "label": "HOME",
  "address_line_1": "...",
  "city": "Bangalore",
  "pincode": "560001",
  "latitude": 12.9716,
  "longitude": 77.5946
}
```

---

## List Addresses

GET

```http
/addresses
```

---

# Pass APIs

## Purchase Pass

POST

```http
/passes/purchase
```

Request:

```json
{
  "plan_code": "HOMECARE_PASS"
}
```

Response:

```json
{
  "success": true,
  "data": {
    "payment_order_id": "..."
  }
}
```

---

## List Passes

GET

```http
/passes
```

---

## Pass Details

GET

```http
/passes/{pass_id}
```

---

# Booking APIs

## Create Booking

POST

```http
/bookings
```

Request:

```json
{
  "pass_id": "uuid",
  "address_id": "uuid",
  "category": "PLUMBER",
  "scheduled_at": "2026-01-15T10:00:00Z"
}
```

Response:

```json
{
  "success": true,
  "data": {
    "booking_id": "uuid",
    "status": "PENDING_ASSIGNMENT"
  }
}
```

---

## List Bookings

GET

```http
/bookings
```

---

## Booking Details

GET

```http
/bookings/{booking_id}
```

---

## Cancel Booking

POST

```http
/bookings/{booking_id}/cancel
```

---

## Rate Booking

POST

```http
/bookings/{booking_id}/rate
```

Request:

```json
{
  "rating": 5,
  "review": "Excellent service"
}
```

---

# Worker APIs

## Get Profile

GET

```http
/workers/me
```

---

## Update Availability

POST

```http
/workers/availability
```

Request:

```json
{
  "is_available": true
}
```

---

## List Assignments

GET

```http
/workers/assignments
```

---

## Accept Assignment

POST

```http
/workers/assignments/{booking_id}/accept
```

---

## Reject Assignment

POST

```http
/workers/assignments/{booking_id}/reject
```

---

## Check-In

POST

```http
/workers/bookings/{booking_id}/check-in
```

Request:

```json
{
  "latitude": 12.9716,
  "longitude": 77.5946
}
```

---

## Upload Before Photo

POST

```http
/workers/bookings/{booking_id}/before-photo
```

---

## Upload After Photo

POST

```http
/workers/bookings/{booking_id}/after-photo
```

---

## Check-Out

POST

```http
/workers/bookings/{booking_id}/check-out
```

---

# Payment APIs

## Verify Payment

POST

```http
/payments/verify
```

Request:

```json
{
  "razorpay_order_id": "...",
  "razorpay_payment_id": "...",
  "razorpay_signature": "..."
}
```

---

## Payment History

GET

```http
/payments
```

---

# Support APIs

## Create Ticket

POST

```http
/tickets
```

Request:

```json
{
  "booking_id": "uuid",
  "subject": "Worker did not arrive",
  "description": "..."
}
```

---

## List Tickets

GET

```http
/tickets
```

---

## Ticket Details

GET

```http
/tickets/{ticket_id}
```

---

# Admin APIs

## Dashboard Summary

GET

```http
/admin/dashboard
```

---

## Manual Assignment

POST

```http
/admin/bookings/{booking_id}/assign
```

Request:

```json
{
  "worker_id": "uuid"
}
```

---

## Refund Payment

POST

```http
/admin/payments/{payment_id}/refund
```

---

# Error Codes

Authentication:

```text
INVALID_OTP

OTP_EXPIRED

TOKEN_EXPIRED

UNAUTHORIZED
```

---

Booking:

```text
BOOKING_NOT_FOUND

INVALID_BOOKING_STATUS

NO_WORKER_AVAILABLE
```

---

Payment:

```text
PAYMENT_FAILED

PAYMENT_NOT_FOUND

REFUND_FAILED
```

---

Worker:

```text
WORKER_NOT_AVAILABLE

WORKER_NOT_VERIFIED
```

---

# Rate Limits

OTP APIs:

```text
5 requests/hour
```

---

Authenticated APIs:

```text
100 requests/minute
```

---

Admin APIs:

```text
300 requests/minute
```

---

# API Versioning

Current:

```text
/api/v1
```

Future:

```text
/api/v2
```

Breaking changes require a new version.

---

# Outcome

Defines all API contracts required by Customer App, Worker App, Admin Portal, and Backend Services, serving as the implementation contract for Habito engineering teams.