# Failure Cascade Analysis: SwiftEats Monolith Under Surge

## 1. Traffic Simulation Math

- **Total Target User Base:** 180,000,000 users
- **Push Notification Click-Through Rate (CTR):** 8%
- **Total Concurrent Users hitting the app:** $180,000,000 \times 0.08 = 14,400,000\text{ users}$
- **Concentrated Spike Window:** 60 seconds
- **API Requests per User in the first 60 seconds:** 3 requests (1. Cold Launch Splash/Config, 2. Fetch Menu/Active Promo Validation, 3. Checkout Order Submission)

### Peak Requests Per Second (RPS) Calculation:
$$\text{Peak RPS} = \frac{\text{Active Users} \times \text{API Calls per User}}{\text{Spike Window (Seconds)}}$$
$$\text{Peak RPS} = \frac{14,400,000 \times 3}{60} = \frac{43,200,000}{60} = 720,000\text{ RPS}$$

Our current monolith must handle a peak surge of **720,000 RPS**.

---

## 2. Component Capacity Numbers & Connection Exhaustion Math

- **PostgreSQL Max Connections:** 100
- **Node.js Event Loop Saturation Limit:** ~12,000 RPS (assuming pure in-memory or unblocked execution)
- **Node.js Maximum Heap Buffer (4GB RAM):** ~15,000 in-flight requests queued before Out-Of-Memory (OOM) crash.
- **Average Query Execution Time (Non-Payment):** $15\text{ ms} = 0.015\text{ seconds}$
- **Average External Payment Gateway Latency (Razorpay):** $500\text{ ms} = 0.5\text{ seconds}$
- **Traffic Composition During Peak Surge:** 95% Non-Payment Queries, 5% Payment Submissions

### Database Connection Pool Exhaustion Formula:
$$\text{Connections Held} = (\text{Non-Payment RPS} \times \text{Query Time}) + (\text{Payment RPS} \times \text{Payment Hold Time})$$

Let $R$ be the total system RPS.
$$\text{Connections Held} = (0.95R \times 0.015) + (0.05R \times 0.5)$$
$$\text{Connections Held} = 0.01425R + 0.025R = 0.03925R$$

Database pool exhaustion occurs exactly when $\text{Connections Held} = 100$:
$$0.03925R = 100$$
$$R = \frac{100}{0.03925} \approx 2,547.77\text{ RPS}$$

The PostgreSQL connection pool will exhaust completely at **2,548 RPS**.

---

## 3. The Cascade: System Breakdowns by RPS Trigger

### 1. PostgreSQL Connection Pool Exhaustion
- **Severity:** CRITICAL
- **Trigger Threshold:** 2,548 RPS
- **User Experience:** Immediate HTTP 500 Internal Server Errors or infinite loading spinners spinning endlessly until request timeouts hit.
- **Downstream Impact:** Node.js execution workers remain stuck waiting for a database connection socket to open, which rapidly builds up the internal HTTP request queue.

### 2. Synchronous Payment Call Amplification
- **Severity:** CRITICAL
- **Trigger Threshold:** ~3,000 RPS
- **User Experience:** Money is debited from bank accounts, but the app crashes before confirming the order, leaving users with no food and a pending charge.
- **Downstream Impact:** As Razorpay response times slow down under pressure from 200ms to 2,000ms, database connection hold times jump from 0.5s to 2.0s. This drops the connection pool exhaustion threshold from 2,548 RPS down to less than 900 RPS.

### 3. Static Asset NIC Saturation
- **Severity:** HIGH
- **Trigger Threshold:** ~5,000 RPS
- **User Experience:** App assets, images, layout graphics, and CSS files fail to load, resulting in a completely broken, plain-text unstyled layout.
- **Downstream Impact:** Serving heavy image files directly from the single Node.js process consumes the single network interface card (NIC) bandwidth, starving the core API routes of network throughput.

### 4. Node.js Event Loop & Memory Saturation (OOM)
- **Severity:** CRITICAL
- **Trigger Threshold:** ~12,000 - 15,000 RPS
- **User Experience:** The app stops responding entirely; users receive a white screen or a "Gateway Timeout" error.
- **Downstream Impact:** The single Node.js process runs out of memory (OOM) trying to buffer thousands of stuck requests, causing the process to drop dead completely.

### 5. Promo Code Concurrent Race Conditions
- **Severity:** HIGH
- **Trigger Threshold:** Concurrent order processing at any volume over 1,000 RPS.
- **User Experience:** Promo code validation fails to track usage limits correctly, allowing budget limits to be bypassed or incorrectly rejecting valid entries.
- **Downstream Impact:** Simultaneous transactions execute un-isolated `SELECT count(*) FROM orders WHERE promo='50OFF'` reads before executing corresponding writes, causing massive financial leakage due to database write-skews.

---

## 4. The Timeline of the Crash

- **T+0s (08:00:00 PM):** Push notification dispatched to 180 million users.
- **T+5s (08:00:05 PM):** Traffic surges from a steady state of 400 RPS up to 10,000 RPS. PostgreSQL connection pool exhausts instantly.
- **T+15s (08:00:15 PM):** Network interface card saturates due to streaming static graphics. Node.js request queue climbs past 15,000 pending items. Event loop latency hits 12,000ms.
- **T+30s (08:00:30 PM):** Node.js process runs out of memory (OOM) and crashes. The single server IP rejects all TCP connection handshakes.
- **T+5m (08:05:00 PM):** Users repeatedly force-restart their apps and spam click submit buttons, compounding the traffic load. The CTO joins the emergency bridge line.
- **T+15m (08:15:00 PM):** SRE attempts a manual restart of the Node.js process. The server boots up but immediately crashes again within 3 seconds due to the massive backlog of incoming retries.
- **T+45m (08:45:00 PM):** Razorpay reporting hooks show thousands of orphaned, successful charges with missing internal database order fulfillments.
- **T+2h (10:00:00 PM):** The match draws to a close. External user traffic drops naturally. The database is manually restarted, and custom scripts are deployed to clean up corrupted or double-charged transaction entries.