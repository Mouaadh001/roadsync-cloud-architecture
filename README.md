# RoadSync — National Logistics & Fleet Intelligence Platform (AWS Architecture)

**Designed by Ali Boukermouche — CS Student @ ESI-SBA | Cloud Security**
## 🏗️ Architecture
![RoadSync Architecture](roadsync-architecture.png)
## 📌 Overview
RoadSync is a national courier and freight operator with 7,500 vehicles and 200,000 parcels/day. This project is a **secure, highly available, multi-account AWS architecture** designed to deliver:
- Real-time vehicle and parcel visibility
- Reliable event capture from drivers on poor connectivity
- Trustworthy proof of delivery + automated cash reconciliation
- Analytics to cut cost per delivery
- Survival of a data-center failure (Multi-AZ)
- Data residency enforcement (personal data stays in one region)

## 📊 Project Status
| Phase | Scope | Status |
|-------|-------|--------|
| 1 | Network (VPC, subnets, route tables, NAT, endpoints) | ✅ Implemented in AWS Console |
| 2 | Compute (ALB, Auto Scaling Group, Batch, EventBridge schedule) | ✅ Implemented in AWS Console |
| 3–11 | Ingestion, storage, databases, decoupling, analytics, security, delivery, monitoring, DR | 📐 Designed and documented |

Phases 3–11 are intentionally not built by hand in the console. They will be implemented as **Terraform** code (v2) for repeatability and version control.

## 🏗️ Target Architecture
✅ = implemented, 📐 = designed

- ✅ **Network:** VPC (10.0.0.0/16) across 2 AZs, 4 tiers (Public, App, Data, Analytics), IGW, 2 NAT Gateways, S3 Gateway Endpoint. 📐 CloudWatch Logs Interface Endpoint, VPC Flow Logs, Site-to-Site VPN (simulated).
- ✅ **Compute:** ALB + Auto Scaling Group (EC2), AWS Batch (Spot) triggered by EventBridge Scheduler. 📐 ECS Fargate, Lambda, SSM Session Manager (no SSH).
- 📐 **Ingestion:** IoT Core → Kinesis Data Streams → Lambda (alerts + state) + Firehose → S3 Data Lake.
- 📐 **Storage:** S3 (raw/curated/serving + media), EFS, S3 Object Lock, Multipart Upload + Transfer Acceleration, Pre-Signed URLs.
- 📐 **Databases:** Aurora Multi-AZ + Read Replicas, DynamoDB (state + TTL), ElastiCache Redis, Secrets Manager (rotation).
- 📐 **Decoupling:** SQS (Standard + FIFO) + DLQ, SNS Fan-Out, Step Functions, DynamoDB idempotency.
- 📐 **Analytics:** Glue, Athena, Lake Formation (PII masking), QuickSight, Redshift (optional).
- 📐 **Security:** Organizations + SCPs, IAM Identity Center (MFA), Cognito, KMS CMKs, ACM, WAF, GuardDuty, Inspector, Macie, Config + Remediations, CloudTrail (Object Lock).
- 📐 **Global Delivery:** CloudFront (OAC + WAF), Route 53 failover to S3 maintenance page, API Gateway.
- 📐 **Monitoring:** CloudWatch, X-Ray, AWS Backup, Budgets + Cost Explorer.
- 📐 **DR & Residency:** RTO/RPO defined, Multi-AZ, region `eu-north-1`, SCPs deny other regions.

## 🖼️ Screenshots (Phases 1–2, Implemented in Console)
![Subnets](screenshots/01-vpc-subnets.png)
![Route Tables](screenshots/02-route-tables-endpoints.png)
![ALB](screenshots/03-alb.png)
![ASG](screenshots/04-asg.png)
![Batch](screenshots/05-batch-compute.png)
![EventBridge](screenshots/06-eventbridge-schedule.png)

## 🧠 Design Decisions
See [`architecture/design-decisions.md`](architecture/design-decisions.md).

## 🛡️ Security Design Principles
- No long-lived access keys: IAM Roles + SSM Session Manager only.
- Encryption at rest (KMS CMKs) and in transit (ACM/TLS).
- SCPs to enforce region residency (`eu-north-1`) and block public storage.
- CloudTrail logs in S3 with Object Lock (WORM).

## 🚀 Next Steps (v2)
- Rebuild and extend (Phases 3–11) with **Terraform**
- Add **CI/CD** (GitHub Actions) with security scanning
- Add **containers (ECS/EKS)** and **multi-region DR**

## 👤 Author
**Ali Boukermouche** — [LinkedIn](https://www.linkedin.com/in/ali-boukermouche-85867030a/) · [GitHub](https://github.com/Mouaadh001)
