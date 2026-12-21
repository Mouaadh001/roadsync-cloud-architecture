# RoadSync — National Logistics & Fleet Intelligence Platform (AWS Architecture)

**Designed by Ali Boukermouche— CS Student @ ESI-SBA | Cloud & Cloud Security**

## 📌 Overview
RoadSync is a national courier and freight operator with 7,500 vehicles and 200,000 parcels/day. This project is a **secure, highly available, multi-account AWS architecture** designed to deliver:
- Real-time vehicle and parcel visibility
- Reliable event capture from drivers on poor connectivity
- Trustworthy proof of delivery + automated cash reconciliation
- Analytics to cut cost per delivery
- Survival of a data-center failure (Multi-AZ)
- Data residency enforcement (personal data stays in one region)

> **Status:** Phases 1–2 (Network + Compute) were implemented manually in the AWS Console. Phases 3–11 are fully designed and documented (ready for Terraform v2).

## 🏗️ Architecture (High Level)
- **Network:** VPC (10.0.0.0/16) across 2 AZs, 4 tiers (Public, App, Data, Analytics), 1 IGW, 2 NAT Gateways, S3 Gateway Endpoint, CloudWatch Logs Interface Endpoint, VPC Flow Logs, Site-to-Site VPN (simulated).
- **Compute:** ALB + Auto Scaling Group (EC2), ECS Fargate (container workload), AWS Batch (Spot, nightly analytics), Lambda (event-driven), SSM Session Manager (no SSH).
- **Ingestion:** IoT Core → Kinesis Data Streams → Lambda (alerts + state) + Firehose → S3 Data Lake.
- **Storage:** S3 (raw/curated/serving + media), EFS (shared templates), S3 Object Lock (archive), Multipart Upload + Transfer Acceleration, Pre-Signed URLs.
- **Databases:** Aurora Multi-AZ + Read Replicas, DynamoDB (current state + TTL), ElastiCache Redis (cache), Secrets Manager (automatic rotation).
- **Decoupling:** SQS (Standard + FIFO) + DLQ, SNS Fan-Out, Step Functions (multi-step workflow), EventBridge + Batch (scheduled jobs), DynamoDB idempotency.
- **Analytics:** Glue Crawler/ETL/Catalog, Athena, Lake Formation (PII masking), QuickSight, Redshift (optional).
- **Security:** AWS Organizations + SCPs, IAM Identity Center (MFA), Cognito (customers/drivers), KMS (CMKs), ACM, API Gateway Usage Plans, WAF, GuardDuty, Inspector, Macie, Config + Remediations, CloudTrail (Object Lock), VPC Flow Logs.
- **Global Delivery:** CloudFront (OAC + WAF + Edge Functions), Route 53 (Failover to S3 maintenance page), API Gateway, Pre-Signed URLs.
- **Monitoring:** CloudWatch (Logs/Metrics/Dashboards/Alarms/Insights), X-Ray, AWS Backup, Budgets + Cost Explorer.
- **DR & Residency:** RTO/RPO defined, Multi-AZ, region `eu-north-1`, SCPs deny other regions, Config rules, CloudTrail audit.

## 🖼️ Screenshots (Implemented in Console)
![Subnets](screenshots/01-vpc-subnets.png)
![Route Tables](screenshots/02-route-tables-endpoints.png)
![ALB](screenshots/03-alb.png)
![ASG](screenshots/04-asg.png)
![Batch](screenshots/05-batch-compute.png)
![EventBridge](screenshots/06-eventbridge-schedule.png)
## 🧠 Design Decisions
See [`architecture/design-decisions.md`](architecture/design-decisions.md).

## 🛡️ Security Notes
- No long-lived access keys. IAM Roles + SSM Session Manager only.
- All data encrypted at rest (KMS CMKs) and in transit (ACM/TLS).
- SCPs enforce region residency (`eu-north-1`) and block public storage.
- CloudTrail logs stored in S3 with Object Lock (WORM).

## 🚀 Next Steps (v2)
- Rebuild with **Terraform**
- Add **CI/CD** (GitHub Actions) with security scanning
- Add **containers (ECS/EKS)** and **multi-region DR**

## 👤 Author
**Ali Boukermouche** — [LinkedIn](https://www.linkedin.com/in/ali-boukermouche-85867030a/) · [GitHub](https://github.com/Mouaadh001)
