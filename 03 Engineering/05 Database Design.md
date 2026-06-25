## Document Status

Approved

Version: 1.0

Owner: CTO Office

Related Documents

- [[01 Domain Model]]
- [[02 Service Architecture]]
- [[01 System Architecture]]
- [[02 Event Catalog]]
- [[03 State Machines]]

---

# Purpose

Defines the database architecture for Habito.

This document is the source of truth for:

- PostgreSQL Schema
- Relationships
- Constraints
- Indexing
- Query Patterns

---

# Database Principles

## Principle 1

PostgreSQL Is Source Of Truth

All business data must live in PostgreSQL.

Redis is cache only.

---

## Principle 2

UUID Primary Keys

Every table uses UUID.

Example:

```sql
id UUID PRIMARY KEY
```

Reason:

- Distributed Friendly
- Secure
- Non Sequential

---

## Principle 3

Audit First

Every table includes:

```sql
created_at
updated_at
created_by
updated_by
```

---

## Principle 4

Soft Delete

Business records are never physically deleted.

```sql
deleted_at
```

Used where applicable.

---

# Core Schemas

## auth

Tables:

- sessions
- refresh_tokens
- otp_requests

---

## customer

Tables:

- customers
- customer_addresses

---

## worker

Tables:

- workers
- worker_documents
- worker_availability
- worker_locations

---

## pass

Tables:

- passes
- credit_ledger

---

## booking

Tables:

- bookings
- booking_photos
- ratings

---

## payment

Tables:

- payments
- refunds

---

## support

Tables:

- tickets
- ticket_comments

---

## analytics

Tables:

- analytics_events

---

## system

Tables:

- outbox_events
- audit_logs

---

# Naming Convention

Tables:

snake_case

Example:

```sql
customer_addresses
worker_documents
credit_ledger
```

---

Columns:

snake_case

Example:

```sql
customer_id
booking_id
created_at
```

---

# Customer Tables

## customers

Purpose:

Stores customer profiles.

Columns:

```sql
id UUID PK

mobile_number VARCHAR(20)

full_name VARCHAR(200)

email VARCHAR(255)

status VARCHAR(50)

created_at TIMESTAMP

updated_at TIMESTAMP
```

Indexes:

```sql
mobile_number UNIQUE
```

---

## customer_addresses

Purpose:

Customer service locations.

Columns:

```sql
id UUID PK

customer_id UUID FK

label

address_line_1

address_line_2

city

state

pincode

latitude

longitude

is_default
```

Indexes:

```sql
customer_id
```

---

# Worker Tables

## workers

Columns:

```sql
id UUID PK

mobile_number

full_name

status

category

rating

verification_status
```

Indexes:

```sql
mobile_number UNIQUE

status

category
```

---

## worker_locations

Purpose:

Dispatch Engine

Columns:

```sql
id UUID PK

worker_id UUID FK

location GEOGRAPHY

updated_at
```

Indexes:

```sql
GIST(location)
```

PostGIS Enabled.

---

## worker_availability

Columns:

```sql
worker_id UUID

is_available

last_available_at
```

---

# Pass Tables

## passes

Columns:

```sql
id UUID PK

customer_id UUID FK

status

credits_total

credits_remaining

activated_at

expires_at
```

Indexes:

```sql
customer_id

status

expires_at
```

---

## credit_ledger

Purpose:

Immutable Credit History

Columns:

```sql
id UUID PK

pass_id UUID FK

booking_id UUID

transaction_type

credits

created_at
```

Examples:

- CREDIT_GRANTED
- CREDIT_CONSUMED
- CREDIT_RESTORED

---

# Booking Tables

## bookings

Columns:

```sql
id UUID PK

customer_id UUID

worker_id UUID

pass_id UUID

address_id UUID

category

status

scheduled_at

completed_at
```

Indexes:

```sql
customer_id

worker_id

status

scheduled_at
```

---

## booking_photos

Columns:

```sql
id UUID PK

booking_id UUID

photo_type

file_url
```

photo_type:

```text
BEFORE
AFTER
```

---

## ratings

Columns:

```sql
id UUID PK

booking_id UUID

customer_id UUID

worker_id UUID

rating

review
```

---

# Payment Tables

## payments

Columns:

```sql
id UUID PK

customer_id UUID

pass_id UUID

provider

provider_payment_id

amount

status
```

Indexes:

```sql
provider_payment_id UNIQUE
```

---

## refunds

Columns:

```sql
id UUID PK

payment_id UUID

amount

status

reason
```

---

# Support Tables

## tickets

Columns:

```sql
id UUID PK

customer_id UUID

booking_id UUID

status

priority
```

---

## ticket_comments

Columns:

```sql
id UUID PK

ticket_id UUID

author_id UUID

comment
```

---

# Event Tables

## outbox_events

Purpose:

Reliable Event Delivery

Columns:

```sql
id UUID PK

event_type

aggregate_type

aggregate_id

payload JSONB

status

created_at
```

Indexes:

```sql
status

created_at
```

---

## analytics_events

Purpose:

Business Analytics

Columns:

```sql
id UUID PK

event_name

entity_type

entity_id

payload JSONB

occurred_at
```

---

# Audit Tables

## audit_logs

Columns:

```sql
id UUID PK

user_id

role

action

entity

entity_id

metadata JSONB

created_at
```

---

# Partitioning Strategy

Do Not Partition Initially.

Partition Later:

- analytics_events
- audit_logs
- outbox_events

At:

10M+ Records

---

# Indexing Strategy

Index:

- Foreign Keys
- Search Columns
- Status Columns
- Date Columns

Avoid:

Over Indexing

---

# Database Decisions

ADR-031

UUID Primary Keys

---

ADR-032

PostGIS Enabled

---

ADR-033

Outbox Pattern Table

---

ADR-034

Soft Delete Strategy

---

# Outcome

Defines the complete PostgreSQL schema foundation for Habito and serves as the blueprint for migrations, repositories, APIs, and backend implementation.