# AWS Infrastructure Financial Cost Specification

## 1. Baseline Steady-State Architecture (Monthly Operating Expense)

Operating 24/7/365 to handle standard daily operations:

### 1. ECS Fargate Application Compute
- **Configuration:** 4 Tasks running continuously (each with 2 vCPU, 4GB RAM).
- **Pricing:** $0.04048 per vCPU-hour + $0.004445 per GB-RAM-hour.
- **Math:** $$\text{vCPU Cost} = 4 \times 2 \times 720 \times \$0.04048 = \$233.16$$
  $$\text{RAM Cost} = 4 \times 4 \times 720 \times \$0.004445 = \$51.21$$
- **Line Item Total:** **$284.37 / mo**

### 2. Amazon RDS PostgreSQL Primary Database
- **Configuration:** 1 x `db.r6g.xlarge` instance (4 vCPU, 32GB RAM).
- **Pricing:** $0.524 per hour.
- **Math:** $1 \times \$0.524 \times 720\text{ hours}$
- **Line Item Total:** **$377.28 / mo**

### 3. Amazon RDS Aurora Read Replicas
- **Configuration:** 2 x `db.r6g.large` instances (2 vCPU, 16GB RAM).
- **Pricing:** $0.262 per hour each.
- **Math:** $2 \times \$0.262 \times 720\text{ hours}$
- **Line Item Total:** **$377.28 / mo**

### 4. Amazon ElastiCache for Redis Cluster
- **Configuration:** 2-node cluster using `cache.m6g.large` instances (2 vCPU, 6.38GB RAM).
- **Pricing:** $0.136 per hour each.
- **Math:** $2 \times \$0.136 \times 720\text{ hours}$
- **Line Item Total:** **$195.84 / mo**

### 5. Application Load Balancer (ALB)
- **Configuration:** 1 active load balancer processing an average of 5 LCU daily.
- **Pricing:** $0.0225/hr base cost + $0.008/LCU-hour.
- **Math:** $(\$0.0225 \times 720) + (5 \times \$0.008 \times 720)$
- **Line Item Total:** **$45.00 / mo**

### 6. Amazon CloudFront CDN & Core Networking
- **Configuration:** 2 TB standard global edge output transfer + request counts.
- **Pricing:** ~$0.085 per GB average transfer.
- **Math:** $2,000\text{ GB} \times \$0.085$
- **Line Item Total:** **$170.00 / mo**

### 7. Amazon SQS
- **Configuration:** 20 million standard message operations.
- **Pricing:** $0.40 per million messages.
- **Math:** $20 \times \$0.40$
- **Line Item Total:** **$8.00 / mo**

### **Baseline Monthly Infrastructure Total: $1,457.77 / month**

---

## 2. Peak Scale Surge Event Window (4-Hour World Cup Profile)

The infrastructure footprint required to scale out dynamically to handle the 720,000 Peak RPS surge over a 4-hour window:

### 1. ECS Fargate Scaled Compute Cluster
- **Configuration:** Scales up from 4 tasks to **120 tasks** (an additional 116 tasks active for 4 hours).
- **Math:** $$\text{vCPU Cost} = 116 \times 2 \times 4 \times \$0.04048 = \$37.56$$
  $$\text{RAM Cost} = 116 \times 4 \times 4 \times \$0.004445 = \$8.25$$
- **Surge Total:** **$45.81**

### 2. Application Load Balancer Surge Sizing
- **Configuration:** Scales up processing capability to handle **450 LCU** during peak notification delivery windows.
- **Math:** $450\text{ LCU} \times \$0.008 \times 4\text{ hours}$
- **Surge Total:** **$14.40**

### 3. CloudFront Surge Bandwidth Output
- **Configuration:** Massive surge delivery of roughly 8 TB of cached content within the 4-hour window.
- **Math:** $8,000\text{ GB} \times \$0.085$
- **Surge Total:** **$680.00**

### 4. Amazon SQS Event Spike
- **Configuration:** Processing 50 million system message transactions.
- **Math:** $50 \times \$0.40$
- **Surge Total:** **$20.00**

### **Peak 4-Hour Event Window Extra Cost: $760.21**

---

## 3. Executive Business Justification & ROI

An unmitigated crash during the World Cup Final would result in an estimated 45-minute outage during peak order volume. In our industry, an outage during an event of this scale represents a revenue loss rate of approximately **₹4.2 crore ($500,000 USD) per minute**.

- **Total Estimated Financial Loss from a 45-Minute Outage:** $45 \times \$500,000 = \$22,500,000\text{ USD}$
- **Total Combined Monthly Infrastructure Investment:** $\$1,457.77 + \$760.21 = \$2,217.98\text{ USD}$

### Outage Cost vs. Infrastructure Investment:
$$\text{ROI Ratio} = \frac{\text{Potential Outage Revenue Loss}}{\text{Scale Infrastructure Monthly Cost}} = \frac{\$22,500,000}{\$2,217.98} \approx 10,144.36$$

Investing **$2,218** to secure our infrastructure provides an ROI factor of over **10,000x**. This investment completely neutralizes a catastrophic business risk, making it an undeniable business imperative.