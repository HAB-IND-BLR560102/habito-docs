## Document Status

Approved

Version: 2.0

Owner: CTO Office

Related Documents

- System Architecture.md
- Service Architecture.md
- Security Architecture.md
- Scalability Architecture.md
- Non Functional Requirements.md

---

# Purpose

Defines the deployment architecture of Habito.

This document covers:

- AWS Infrastructure
- Environment Strategy
- CI/CD
- Networking
- Monitoring
- Logging
- Backup Strategy
- Disaster Recovery

---

# Deployment Philosophy

Principles:

- Cloud Native
- Managed Services First
- Container First
- Infrastructure As Code
- Cost Efficient
- Production Safe

---

# Cloud Provider

Provider:

AWS

Reason:

- Mature Ecosystem
- Scalability
- Reliability
- Startup Credits
- Managed Services

---

# Environment Strategy

## Development

Purpose:

Developer Environment

Characteristics:

- Shared Infrastructure
- Reduced Cost
- Mock Services Allowed

---

## Staging

Purpose:

QA Validation

Characteristics:

- Production Like
- Real Integrations
- Regression Testing

---

## Production

Purpose:

Customer Traffic

Characteristics:

- High Availability
- Monitoring Enabled
- Backup Enabled

---

# High Level Deployment Architecture

```text
Internet

↓

Route53

↓

AWS WAF

↓

Application Load Balancer

↓

ECS Fargate Cluster

├── API Service
├── Background Worker
└── Scheduled Jobs

↓

RDS PostgreSQL
Redis
S3

↓

CloudFront

↓

External Services

- Razorpay
- FCM
- MSG91
- Sentry
```

---

# Networking Architecture

## VPC

Dedicated VPC

CIDR:

10.0.0.0/16

---

## Public Subnets

Contains:

- Load Balancer
- NAT Gateway

---

## Private Subnets

Contains:

- ECS Tasks
- PostgreSQL
- Redis

---

## Security Principle

Database and Redis never exposed publicly.

---

# DNS Architecture

Service:

Route53

Domains:

```text
habito.in

api.habito.in

admin.habito.in
```

---

# SSL Architecture

Provider:

AWS Certificate Manager

---

Requirement:

HTTPS Everywhere

---

Certificates:

- Root Domain
- Wildcard Domain

---

# Compute Layer

## Container Runtime

Docker

---

## Container Registry

Amazon ECR

---

## Orchestration

AWS ECS Fargate

Reason:

- No Server Management
- Auto Scaling
- Managed Infrastructure

---

# ECS Services

## API Service

Purpose:

Serve Customer, Worker and Admin APIs

Initial Capacity:

2 Tasks

---

Scaling:

CPU Based

Memory Based

---

## Worker Service

Purpose:

Background Processing

Responsibilities:

- Notifications
- Outbox Events
- Cleanup Jobs
- Expiry Jobs

Initial Capacity:

1 Task

---

## Scheduler

Purpose:

Cron Jobs

Examples:

- Pass Expiry
- Reminder Notifications
- Analytics Aggregation

---

# Database Layer

## Primary Database

Amazon RDS PostgreSQL

Version:

Latest Stable LTS

---

## Configuration

Instance:

db.t4g.medium

Storage:

100 GB SSD

---

## Availability

Production:

Multi-AZ

---

## Read Replica

Not Required Initially

Enabled At:

10k+ Customers

---

# Database Connection Management

## RDS Proxy

Enabled

Purpose:

- Connection Pooling
- Faster Scaling
- Reduced Connection Exhaustion

---

# Cache Layer

## Redis

Service:

Amazon ElastiCache

---

Use Cases:

- OTP Storage
- Sessions
- Rate Limiting
- Dispatch Cache

---

Initial Configuration:

Single Node

---

Scale Configuration:

Redis Cluster

---

# Storage Layer

## AWS S3

Stores:

- Worker Documents
- Before Photos
- After Photos
- Generated Reports

---

## Bucket Strategy

```text
habito-prod-assets

habito-prod-documents

habito-prod-photos
```

---

## Access Control

Private Buckets

Signed URLs Only

---

# CDN Architecture

## CloudFront

Purpose:

- Faster Asset Delivery
- Reduced S3 Latency
- Improved User Experience

---

Used For:

- Images
- Documents
- Static Assets

---

# CI/CD Architecture

## Source Control

GitHub

---

## Branch Strategy

```text
main

develop

feature/*
```

---

# Deployment Pipeline

```text
Developer

↓

Pull Request

↓

Code Review

↓

GitHub Actions

↓

Lint

↓

Unit Tests

↓

Build Docker Image

↓

Push To ECR

↓

Deploy ECS
```

---

# Release Strategy

## Staging

Automatic

---

## Production

Manual Approval Required

---

# Monitoring Architecture

## Metrics

Tool:

Prometheus

---

Monitor:

- CPU
- Memory
- API Latency
- Error Rate
- Database Connections

---

## Dashboards

Tool:

Grafana

---

Dashboards:

- Application
- Infrastructure
- Business Metrics

---

# Logging Architecture

## Tool

Loki

---

Log Sources:

- API Logs
- Worker Logs
- Audit Logs
- Security Logs

---

## Correlation IDs

Every request includes:

```text
X-Request-ID
```

Purpose:

End To End Tracing

---

# Error Tracking

## Tool

Sentry

---

Track:

- Backend Errors
- Mobile Crashes
- Admin Portal Errors

---

# Alerting Architecture

Critical Alerts:

- API Down
- Database Down
- Redis Down
- Payment Failure Spike
- Dispatch Failure Spike

---

Delivery:

- Slack
- Email

---

# Security Controls

## AWS WAF

Enabled

Protects Against:

- SQL Injection
- Bot Attacks
- DDoS

---

## Security Groups

Separate Security Groups For:

- ALB
- ECS
- PostgreSQL
- Redis

---

## Secrets

Stored In:

AWS Secrets Manager

---

# Backup Strategy

## PostgreSQL

Automated Daily Backups

Retention:

30 Days

---

## Point In Time Recovery

Enabled

---

## S3

Versioning Enabled

---

# Disaster Recovery

## Recovery Time Objective

RTO:

4 Hours

---

## Recovery Point Objective

RPO:

15 Minutes

---

# Scaling Strategy

## Stage 1

1,000 Customers

Architecture:

- Single Region
- Single Database
- Single Redis

---

## Stage 2

10,000 Customers

Add:

- Read Replica
- Additional ECS Tasks
- Enhanced Monitoring

---

## Stage 3

100,000 Customers

Add:

- Multiple Read Replicas
- Dedicated Worker Pools
- Event Streaming Layer

---

# Infrastructure As Code

Tool:

Terraform

---

Managed Resources:

- VPC
- ECS
- RDS
- Redis
- S3
- CloudFront
- Route53
- WAF

---

# Estimated Monthly Cost

## MVP

Expected:

₹15,000 - ₹30,000

---

## Growth

10k Customers:

₹50,000 - ₹1,20,000

---

## Scale

100k Customers:

Infrastructure Optimized Based On Traffic

---

# Deployment Decisions

ADR-016

AWS ECS Fargate

Status:

Accepted

---

ADR-017

RDS PostgreSQL

Status:

Accepted

---

ADR-018

RDS Proxy

Status:

Accepted

---

ADR-019

CloudFront CDN

Status:

Accepted

---

ADR-020

AWS WAF

Status:

Accepted

---

ADR-021

Terraform Infrastructure

Status:

Accepted

---

# Outcome

Defines the production deployment architecture for Habito, ensuring secure, scalable, cost-efficient, and highly available infrastructure capable of supporting growth from MVP to large-scale marketplace operations.