## Document Status

Draft

Version: 1.0

Owner: CTO Office

Related Documents

- [[01 System Architecture]]
- [[02 Service Architecture]]
- [[04 Deployment Architecture]]
- [[17 Non Functional Requirements]]

---

# Purpose

Defines how Habito scales from MVP to large-scale operations.

This document covers:

- Application Scaling
- Database Scaling
- Cache Scaling
- Infrastructure Scaling
- Service Extraction Strategy

---

# Scalability Philosophy

Rule:

Never optimize for 1 million users on day one.

Optimize for the next stage.

Scale incrementally.

---

# Growth Stages

## Stage 1

MVP

Target:

- 1,000 Customers
- 100 Workers
- 500 Bookings / Day

Architecture:

- Modular Monolith
- Single PostgreSQL
- Single Redis
- Single AWS Region

---

## Stage 2

Growth

Target:

- 10,000 Customers
- 500 Workers
- 5,000 Bookings / Day

Architecture:

- Horizontal API Scaling
- Redis Expansion
- Read Replicas

---

## Stage 3

Scale

Target:

- 100,000 Customers
- 5,000 Workers
- 50,000 Bookings / Day

Architecture:

- Service Extraction
- Dedicated Workers
- Event Streaming

---

# Application Scaling

## API Layer

Runtime:

Go

---

Scaling Method:

Horizontal

---

Strategy:

Add More Containers

Never increase instance size first.

---

# Stateless Services

All API containers must remain stateless.

Store state in:

- PostgreSQL
- Redis

Only

---

# Database Scaling

## Phase 1

Single PostgreSQL

---

## Phase 2

Primary + Read Replica

---

Read Traffic:

- Analytics    
- Reports
- Dashboards

---

## Phase 3

Partitioning

Potential Tables:

- Events
- Notifications
- Audit Logs

---

# Redis Scaling

## Phase 1

Single Redis Node

---

## Phase 2

Redis Cluster

---

Use Cases:

- Sessions
- Dispatch Cache
- Rate Limiting

---

# Storage Scaling

## AWS S3

Automatically Scalable

No special action required.

---

Stored Assets:

- Worker Documents
- Before Photos
- After Photos

---

# Event Scaling

## MVP

Events Stored In PostgreSQL

---

## Growth Stage

Redis Streams

---

## Scale Stage

Kafka

---

Reasons:

- Event Replay
- Event Processing
- Analytics

---

# Background Processing

## MVP

Single Worker Service

Tasks:

- Notifications
- Refund Processing
- Scheduled Jobs 

---

## Growth

Dedicated Worker Pool

---

## Scale

Multiple Worker Queues

Examples:

- Notifications
- Payments
- Analytics

---

# Service Extraction Strategy

## Current

Modular Monolith

---

## Extraction Trigger

Do not extract based on team preference.

Extract only when:

- Scaling Issues
- Independent Deployments Required
- Ownership Complexity

---

# Extraction Order

Step 1

Notification Service

---

Step 2

Payment Service

---

Step 3

Worker Service

---

Step 4

Dispatch Service

---

Step 5

Booking Service

---

# Geographic Scaling

## Phase 1

Single City

Bangalore

---

## Phase 2

Multi Cluster

Bangalore

---

## Phase 3

Multi City

- Hyderabad
- Pune
- Chennai

---

# Analytics Scaling

## MVP

PostgreSQL

---

## Growth

Read Replica

---

## Scale

Data Warehouse

Potential:

- BigQuery
- Redshift

---

# Monitoring Scaling

## MVP

Prometheus + Grafana

---

## Growth

Centralized Dashboards

---

## Scale

Dedicated Observability Stack

---

# Cost Scaling Principles

Rule 1

Buy Before Build

---

Rule 2

Managed Services First

---

Rule 3

Reduce Operational Overhead

---

Rule 4

Avoid Premature Microservices

---

# Capacity Planning

## Target Capacity

100,000 Customers

---

5,000 Workers

---

50,000 Bookings Per Day

---

Without Full Platform Rewrite

---

# Scalability Decisions

ADR-019

Modular Monolith First

Status:

Accepted

---

ADR-020

Horizontal Scaling Preferred

Status:

Accepted

---

ADR-021

Service Extraction By Need

Status:

Accepted

---

ADR-022

Kafka Only After Scale Justifies It

Status:

Accepted

---

# Outcome

Defines how Habito grows from MVP to large-scale marketplace operations while minimizing technical debt and operational complexity.