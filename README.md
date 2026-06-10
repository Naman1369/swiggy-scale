# SwiftEats High-Scale System Redesign — Scale Simulation Architecture

This project delivers a comprehensive system redesign and architectural rescue strategy for SwiftEats, preparing our platform to handle a massive peak load of **720,000 RPS** during the upcoming World Cup Final promo event.

## Core Scenario Context
- **The Event:** World Cup Final (India vs Pakistan match) at 8:00 PM IST.
- **The Trigger:** A 50% discount promotional push notification sent simultaneously to 180 million users.
- **The Challenge:** Our legacy architecture—consisting of a single Node.js instance backed by a single un-cached PostgreSQL database—faces an expected click-through rate of 8%, generating an immediate traffic spike of 14.4 million concurrent users within 60 seconds.

## Repository Document Index

| Deliverable Specifications Document | Scope & Contents Profile | Key Engineering Takeaways |
| :--- | :--- | :--- |
| **[FAILURE-CASCADE.md](docs/FAILURE-CASCADE.md)** | Mathematical analysis calculating component breakdown thresholds. | Identifies database connection pool exhaustion triggering at 2,548 RPS. |
| **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** | Blueprints for a multi-tier, decoupled, high-availability architecture. | Replaces the monolithic setup with a scalable system using CloudFront, SQS, and auto-scaled container pods. |
| **[COST-ESTIMATE.md](docs/COST-ESTIMATE.md)** | Operational AWS cost calculations using standard instance pricing. | Demonstrates a 10,000x ROI compared to the revenue risk of a production outage. |
| **[RUNBOOK.md](docs/RUNBOOK.md)** | Actionable 2:00 AM incident response guide for on-call engineers. | Provides a 30-second triage decision tree and explicit recovery commands. |

## Key Engineering Insights
- **The Monolith's Point of Collapse:** While our Node.js server can handle roughly 12,000 internal operations per second, the database tier collapses at just **2,548 RPS**. This bottleneck is driven directly by synchronous external payment API calls holding database connections open during network round-trips.
- **Decoupled Architecture Scaling:** Transitioning payment workflows to an asynchronous queuing model (AWS SQS) reduces database connection hold times from 500ms down to 15ms, preventing connection pool starvation under heavy load.

## Technology Stack Profile
- **Application Engine:** Node.js Express Container Clusters
- **Database Storage:** PostgreSQL Primary with high-speed Aurora Read Replicas
- **Cache Infrastructure:** ElastiCache for Redis Distributed Clusters
- **Cloud Infrastructure Network:** Amazon Web Services (AWS Architecture)