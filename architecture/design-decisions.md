# Design Decisions

Status: ✅ implemented in console (Phases 1–2) · 📐 designed, to be built with Terraform (v2)

## 1. Multi-Account Structure 📐
- **Decision:** 3 accounts: Workload, Security/Logging, Shared Services, under AWS Organizations.
- **Why:** Blast-radius isolation, centralized immutable audit logs, SCP guardrails on the workload account.
- **Rejected:** Single account (one compromise exposes everything, logs can be tampered with). Full Control Tower landing zone (too heavy and costly for this scope).
- **Trade-off:** Cross-account roles and networking add complexity.

## 2. Network Tiers ✅
- **Decision:** VPC 10.0.0.0/16, 4 tiers (Public, App, Data, Analytics) across 2 AZs, 2 NAT Gateways (one per AZ), S3 Gateway Endpoint.
- **Why:** Separate security posture per tier; only the ALB is internet-facing; no AZ-level single point of failure for egress.
- **Rejected:** Single NAT Gateway (cheaper, but an AZ failure cuts egress for the other AZ). Flat public subnets (no isolation).
- **Trade-off:** Each NAT Gateway has a fixed hourly cost plus data processing fees. The S3 Gateway Endpoint (free) reduces NAT traffic.

## 3. Compute: ALB + ASG, Batch, EventBridge ✅
- **Decision:** ALB + Auto Scaling Group (min 2, one per AZ) for the app tier; AWS Batch on Spot for nightly analytics, triggered by EventBridge Scheduler.
- **Why:** Multi-AZ availability for the app; Spot cuts batch cost for interruptible, restartable jobs.
- **Rejected:** Single EC2 instance (no HA). On-Demand Batch (higher cost for no benefit on retryable jobs). Cron on EC2 (instance to maintain, no retries).
- **Trade-off:** Spot can be interrupted, so jobs must be idempotent and retryable.

## 4. Real-Time Ingestion 📐
- **Decision:** IoT Core → Kinesis Data Streams (partition key = `vehicle_id`).
- **Why:** 5,000 msg/s burst, ordering per vehicle, replay, and multiple independent consumers (alerts, state, data lake).
- **Rejected:** SQS (no replay, no multi-consumer fan-out on the same data). MSK/Kafka (more operational overhead than needed).
- **Trade-off:** Shard sizing matters: ~1,000 records/s per shard on write, so provisioned mode needs ≥5 shards for the burst, or use on-demand mode (simpler, higher unit cost). Watch for hot shards if vehicle traffic is uneven.

## 5. Async Processing 📐
- **Decision:** SQS Standard for high-volume tasks, SQS FIFO where order matters (e.g., cash reconciliation per parcel), DLQ on both, Lambda consumers, idempotency via DynamoDB.
- **Why:** Decoupling, spike absorption, isolated retries.
- **Rejected:** Direct Lambda invocation (no buffering, failures lost). SNS alone (no persistence for slow consumers).
- **Trade-off:** Standard queues are at-least-once, so consumers must be idempotent. FIFO has lower throughput limits.

## 6. Data Lake 📐
- **Decision:** S3 (raw/curated/serving) + Glue Catalog/ETL + Athena, partitioned Parquet, Lake Formation for PII masking.
- **Why:** Serverless, pay-per-query, cheap storage, fine-grained access control.
- **Rejected:** Redshift as primary store (always-on cost; kept as optional later). Querying Aurora directly (hurts OLTP performance).
- **Trade-off:** Athena latency is seconds to minutes, not milliseconds. Cost is per data scanned, controlled by partitioning and Parquet.

## 7. Security Controls 📐
- **Decision:** KMS CMKs, Secrets Manager rotation, GuardDuty, Macie, Inspector, WAF, Config rules, CloudTrail with Object Lock.
- **Why:** Defense in depth: prevent (SCPs, WAF), detect (GuardDuty, Macie, Inspector, Config), and keep tamper-proof evidence (CloudTrail WORM).
- **Rejected:** AWS-managed keys only (no control over key policy or per-key audit trail).
- **Trade-off:** Per-key and per-service monthly costs; alert volume needs triage.

## 8. Data Residency 📐
- **Decision:** Region `eu-north-1`, enforced by an SCP denying all other regions via `aws:RequestedRegion`, with exceptions for global services (IAM, CloudFront, Route 53, etc.).
- **Why:** Personal data stays in one region, enforced by policy rather than by convention.
- **Rejected:** Relying on team discipline or documentation only.
- **Trade-off:** The SCP must be carefully scoped or it breaks global services. Multi-region DR must stay consistent with residency rules.
- **Validation plan:** Attempt to create a resource in another region from the workload account and confirm an explicit deny in CloudTrail.

## 9. Disaster Recovery 📐
- **Decision:** Multi-AZ for all stateful services (Aurora, ElastiCache, ASG across 2 AZs). Targets: RTO __ min, RPO __ (fill in your numbers).
- **Why:** Survive a data-center (AZ) failure with automatic failover.
- **Rejected for v1:** Multi-region active/passive (higher cost and complexity, and conflicts with single-region residency unless the second region is also permitted). Backup-only (RTO too long).
- **Trade-off:** Multi-AZ does not protect against a full regional outage; that is deferred to v2.
- **Validation plan:** Force an Aurora failover and terminate an instance in one AZ, then measure recovery time against the RTO.
