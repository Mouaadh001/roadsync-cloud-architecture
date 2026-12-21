# Design Decisions

## 1. Multi-Account Structure
- **Decision:** 3 accounts (Workload, Security/Logging, Shared Services).
- **Why:** Blast-radius isolation + centralized audit.

## 2. Network Tiers
- **Decision:** 4 tiers across 2 AZs.
- **Why:** Separate security posture for public, app, data, and analytics.

## 3. Real-Time Ingestion
- **Decision:** IoT Core → Kinesis Data Streams.
- **Why:** 5,000 msg/s burst, ordering per vehicle (Partition Key = vehicle_id), replay for consumers.

## 4. Async Processing
- **Decision:** SQS (Standard/FIFO) + DLQ + Lambda consumers.
- **Why:** Decoupling, spike absorption, retry isolation, idempotency via DynamoDB.

## 5. Data Lake
- **Decision:** S3 raw/curated/serving + Glue Catalog + Athena.
- **Why:** Serverless SQL, cheap, partitioned Parquet.

## 6. Security
- **Decision:** KMS CMKs + Secrets Manager rotation + GuardDuty + Macie + Inspector + WAF.
- **Why:** Defense in depth + compliance.

## 7. Data Residency
- **Decision:** Region `eu-north-1` enforced by SCPs.
- **Why:** Personal data stays in one region; tested by trying to create resources elsewhere.

## 8. DR
- **Decision:** Multi-AZ + RTO/RPO defined.
- **Why:** Survive AZ failure; measured failover test.
