# 2:00 AM Incident Operations Runbook: Database & Compute Restorations

> **CONFIDENTIALITY NOTICE:** For internal use by SRE teams, DevOps clusters, and on-call engineers only. Follow every step sequentially during active outages.

---

## STEP 1: DETECT — Core CloudWatch Alarm Matrix

Monitor these 6 core telemetry metrics to track system health:

| Metric Target | Source Alarm Component | Warning Trigger | Critical Trigger | Emergency Severity |
| :--- | :--- | :--- | :--- | :--- |
| `DBConnectionCount` | PgBouncer Proxy Pool | > 75 Links | > 95 Links | CRITICAL |
| `CPUUtilization` | ECS Fargate Node Nodes | > 70% Scale | > 90% Scale | HIGH |
| `EngineMemoryUsage` | ECS Task Processes | > 75% Allocation | > 90% Allocation | CRITICAL |
| `ApproximateNumberOfMessagesVisible` | SQS Payment Queue | > 5,000 Items | > 25,000 Items | HIGH |
| `CacheMisses` | ElastiCache Redis Nodes | > 15% Miss Rate | > 35% Miss Rate | MEDIUM |
| `HTTP5xxErrorRate` | Load Balancer Targets | > 1% Requests | > 5% Requests | CRITICAL |

---

## STEP 2: TRIAGE — 30-Second Diagnosis Flow

Examine the primary Grafana or CloudWatch metrics dashboard and execute the following step-by-step triage sequence:

[ Is ALB Target 5xx Error Rate > 5%? ]
                                │
                   ┌────────────┴────────────┐
                YES│                         │NO
                   ▼                         ▼
[ Is PgBouncer DB Connection > 95? ]     [ Monitor Dashboard ]
                   │
     ┌─────────────┴─────────────┐
  YES│                           │NO
     ▼                           ▼
[ Go to STEP 3a: Pooler ]     [ Is SQS Message Queue Backlog > 25,000? ]
│
┌─────────────┴─────────────┐
YES│                           │NO
▼                           ▼
[ Go to STEP 3c: SQS ]       [ Is ECS Cluster CPU > 90%? ]
│
┌─────────────┴─────────────┐
YES│                           │NO
▼                           ▼
[ Go to STEP 3b: Compute ]   [ Go to STEP 3d: Redis ]

---

## STEP 3: RESPOND — Mitigation Procedures

### 3a. Mitigating Database Connection Pool Exhaustion
1. Open the terminal workspace and connect to the production infrastructure network.
2. Execute the following CLI command to check for hung or long-running client database transactions:
   ```bash
   aws rds modify-db-parameter-group \
     --db-parameter-group-name swift-pg-group \
     --parameters "ParameterName=idle_in_transaction_session_timeout,ParameterValue=30000,ApplyMethod=immediate"