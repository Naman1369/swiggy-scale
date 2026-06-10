# Redesigned Highly Available Scale Architecture

## 1. Monolith Bottleneck Analysis

[ User Traffic: 720,000 RPS ]
│
▼
┌──────────────────────────────┐
│  Single Node.js Process      │ ◄── ⚠️ NIC Saturation (Serving Images)
│  (1 CPU, 4GB RAM t3.medium)  │ ◄── ⚠️ Event Loop Overload & Heap OOM
└──────────────┬───────────────┘
│
▼
┌──────────────────────────────┐
│   Single PostgreSQL DB       │ ◄── ⚠️ Hard Limit: 100 Connections
│   (No Pooler, No Cache)      │ ◄── ⚠️ Synchronous Payment Holding Block
└──────────────────────────────┘


---

## 2. Redesigned Multi-Tier Scalable System

                    [ User App Traffic ]
                             │
                             ▼
                ┌──────────────────────────┐
                │  CloudFront Edge CDN     │ ◄── Caches Images & Static Assets
                └────────────┬─────────────┘
                             │ (API Traffic Only)
                             ▼
                ┌──────────────────────────┐
                │ Application Load Balancer│ ◄── SSL Termination & Rate Limiting
                └────────────┬─────────────┘
                             │
     ┌───────────────────────┴───────────────────────┐
     ▼                                               ▼
┌────────────────────────────────┐              ┌────────────────────────────────┐
│ ECS Fargate Node.js Cluster A  │              │ ECS Fargate Node.js Cluster B  │
│ (Auto-scaling: CPU > 60%)       │              │ (Core Order Ingestion Engine)  │
└────────┬───────────────┬───────┘              └────────┬───────────────┬───────┘
│               │                               │               │
│ Reads/Writes  │ Cache Lookups                 │ Enqueues      │ Cache/Lock
▼               ▼                               ▼               ▼
┌─────────────────┐    ┌──────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   PgBouncer     │    │  Redis Cluster   │    │  AWS SQS Queue   │    │  Redis Cluster  │
│ (Proxy Pooler)  │    │ (Menu & Promos)  │    │ (Payment Orders) │    │ (Distributed)   │
└────────┬────────┘    └──────────────────┘    └────────┬─────────┘    └─────────────────┘
│                                              │
▼                                              ▼
┌─────────────────┐                            ┌──────────────────┐
│  PostgreSQL     │                            │ Payment Workers  │
│  Primary DB     ├──────────────┐             │ (Async Process)  │
└─────────────────┘              ▼             └────────┬─────────┘
┌─────────────────┐             │
│  Read Replicas  │             ▼
│ (Aurora Config) │       [ Razorpay API ]
└─────────────────┘


---

## 3. Component Justification Table

| Component Added | Failure It Prevents | Detailed Technical Prevention Mechanism |
| :--- | :--- | :--- |
| **CloudFront CDN** | Static Asset NIC Saturation | Caches static assets at international Edge Locations with a 24-hour TTL, ensuring asset traffic never reaches our backend servers. |
| **AWS Application Load Balancer (ALB)** | Single IP Target Ingestion Collapse | Distributes layer-7 incoming connection streams symmetrically across multiple targets while providing early HTTP 429 rate-limiting defenses. |
| **ECS Fargate Pods (Node.js)** | Compute Cluster Failure & Heap OOM | Abstracts scaling out horizontally from 1 instance up to 150 instances, triggered automatically when global CPU usage hits 60%. |
| **ElastiCache for Redis Cluster** | Database Read Overwhelm & Promo Race Condition | Handles heavy database read requests by serving layout data directly from memory. Utilizes atomic Redis distributed locks (`SETNX`) to safely process promo codes without race conditions. |
| **PgBouncer Cluster Layer** | Hard Connection Limit Pool Exhaustion | Acts as a proxy connection manager that multiplexes thousands of active client network connections down into a clean pool of 100 database links. |
| **Aurora Read Replicas** | Database Primary Node Lockup | Offloads all non-transactional read operations (menu views, tracking historical lookups) away from the write-heavy Primary DB node. |
| **AWS SQS Queue Engine** | Synchronous Payment Connection Locking | Converts synchronous execution workflows into an asynchronous message queue. Orders enter a durable buffer immediately, allowing database connections to close before external network calls complete. |
| **Isolated Payment Workers** | System Cascades & Latency Slowdowns | Separate, auto-scaled background consumers pull items from the SQS queue and handle external Razorpay processing asynchronously without impacting core application performance. |