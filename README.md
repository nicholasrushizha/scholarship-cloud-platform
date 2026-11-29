# Scholarship Cloud Platform

A full-stack scholarship discovery and management platform designed to demonstrate practical AWS cloud engineering skills through real-world application development, infrastructure deployment, security implementation, automation, and cost management.

**Project status:** Initial setup and AWS account preparation completed. Application development and cloud infrastructure implementation are upcoming.

---

## 1. Project Overview

The Scholarship Cloud Platform aims to provide a centralized platform where students can discover scholarship opportunities, manage their applications, save opportunities, and receive deadline notifications.

The project will evolve an existing static scholarship website into a full-stack cloud application hosted on Amazon Web Services (AWS).

Beyond application development, this project serves as a practical AWS learning environment, covering cloud architecture, networking, compute, storage, databases, security, monitoring, automation, and infrastructure as code.

The infrastructure will primarily use serverless and managed AWS services where appropriate, alongside traditional AWS architecture labs.

## 2. Project Objectives

The main objectives are to:

- Design and deploy a scalable cloud-based application.
- Develop a frontend and backend integrated with AWS services.
- Implement secure user authentication and authorization.
- Build REST APIs and serverless application components.
- Store and manage application data using AWS databases.
- Implement file uploads and document storage.
- Introduce asynchronous processing and event-driven architecture.
- Configure monitoring, logging, and security controls.
- Explore high availability, backup, and disaster recovery.
- Automate infrastructure deployment using Infrastructure as Code.
- Implement cost monitoring and resource lifecycle management.
- Build practical knowledge aligned with the AWS Certified Solutions Architect – Associate (SAA-C03) certification.

## 3. Planned Application Features

| Feature | Description |
|---|---|
| Scholarship discovery | Browse available scholarship opportunities |
| Search and filtering | Find scholarships using relevant criteria |
| Scholarship details | View eligibility requirements, deadlines, and application information |
| User registration and login | Create accounts and authenticate users |
| User dashboard | Access personal scholarship information |
| Saved scholarships | Bookmark interesting opportunities |
| Application tracking | Track scholarship application progress |
| Document uploads | Store supporting application documents |
| Email notifications | Receive scholarship deadline reminders |
| Administration dashboard | Manage scholarship information and platform content |
| Analytics | Display relevant scholarship and platform statistics |

Features will be implemented incrementally throughout the project.

## 4. Planned AWS Architecture

The project will use a serverless-first architecture, complemented by traditional AWS infrastructure labs.

### Application and Delivery

- Amazon S3 – Static frontend hosting and object storage.
- Amazon CloudFront – Content delivery.
- Amazon Route 53 – DNS management.
- Amazon API Gateway – Backend API management.

### Compute and Application Logic

- AWS Lambda – Serverless application execution.
- Amazon EC2 – Virtual machine and compute architecture labs.
- Elastic Load Balancing – Application traffic distribution.
- EC2 Auto Scaling – Scalable compute infrastructure.

### Identity and Security

- Amazon Cognito – User authentication and identity management.
- AWS IAM – Access control and permissions.
- AWS KMS – Encryption and key management.
- AWS Secrets Manager – Application secrets management.
- AWS WAF – Web application protection.

### Databases and Storage

- Amazon DynamoDB – NoSQL application database.
- Amazon RDS – Relational database architecture.
- Amazon EBS – Block storage.
- Amazon EFS – Shared file storage.
- Amazon S3 – Object storage and supporting documents.

### Integration and Automation

- Amazon SQS – Message queues.
- Amazon SNS – Notifications.
- Amazon EventBridge – Event-driven integrations.
- AWS Step Functions – Workflow orchestration.

### Networking

- Amazon VPC – Network isolation.
- Public and private subnets.
- Internet Gateways.
- NAT Gateways.
- Route tables.
- Security groups and network ACLs.
- VPC endpoints.

### Monitoring and Management

- Amazon CloudWatch – Monitoring and logging.
- AWS CloudTrail – Account activity auditing.
- AWS Backup – Backup management.
- AWS Budgets – Cost monitoring.
- AWS Cost Explorer – Cost analysis.
- AWS Cost Anomaly Detection – Unusual spending detection.

**Note:** These are planned technologies, not a declaration that every service has already been deployed. Services will be introduced when they have a meaningful role in the application or a dedicated learning lab.

## 5. Infrastructure as Code and DevOps

Infrastructure automation will be introduced progressively.

Planned technologies:

- AWS CloudFormation.
- Terraform.
- Git and GitHub.
- CI/CD workflows.
- Automated deployment and configuration management.

CloudFormation will be introduced first, followed by Terraform to compare infrastructure management approaches.

## 6. AWS Certification Alignment

The project is designed to support practical learning for the AWS Certified Solutions Architect – Associate (SAA-C03) certification.

The four examination domains are:

| Domain | Exam Weight |
|---|---:|
| Design Secure Architectures | 30% |
| Design Resilient Architectures | 26% |
| Design High-Performing Architectures | 24% |
| Design Cost-Optimized Architectures | 20% |

The project will maintain documentation and practical labs covering these architectural areas.

The project is a learning and portfolio initiative, not a substitute for the official certification examination.

## 7. Cost Management Strategy

The initial monthly AWS spending target is approximately **$5 USD**.

The project follows a temporary deployment strategy wherever practical:

1. Prepare the infrastructure.
2. Deploy the required AWS resources.
3. Test and verify functionality.
4. Capture screenshots and document the implementation.
5. Destroy temporary resources when the lab is complete.
6. Verify that unnecessary billable resources have been removed.
7. Review AWS Billing and Cost Explorer.

AWS Budgets, Free Tier monitoring, and Cost Anomaly Detection provide additional cost visibility.

The $5 target is not a guaranteed spending cap. AWS services may generate charges beyond this amount, and billing information may be delayed.

## 8. Repository Structure

```text
scholarship-cloud-platform/
│
├── application/
│   ├── frontend/
│   └── backend/
│
├── infrastructure/
│   ├── cloudformation/
│   ├── terraform/
│   └── configurations/
│
├── documentation/
│   ├── architecture/
│   ├── aws-services/
│   ├── implementation/
│   ├── screenshots/
│   ├── security/
│   ├── cost-management/
│   └── disaster-recovery/
│
├── labs/
│   ├── networking/
│   ├── compute/
│   ├── storage/
│   └── databases/
│
├── cost-tracking/
│   └── cleanup-checklists/
│
└── README.md
```

## 9. Current Progress

### Phase 0 – AWS Account Setup and Cost Management

- [x] AWS account created.
- [x] AWS account upgraded to the Paid account plan.
- [x] Root account MFA enabled.
- [x] IAM Identity Center configured.
- [x] Dedicated administrative user created.
- [x] Administrator permission set configured.
- [x] Administrative access verified.
- [x] Billing access configured.
- [x] Monthly AWS budget configured.
- [x] Budget alerts configured at $1, $3, and $5.
- [x] Cost Anomaly Detection configured.
- [x] Free Tier monitoring reviewed and documented.
- [x] Cost Explorer enabled and verified.
- [x] Resource tagging standard documented.
- [x] Resource cleanup procedure documented.

### Phase 0.5 – GitHub Foundation

- [x] Public GitHub repository created.
- [x] Initial project folder structure created.
- [x] Initial repository commit and push completed.
- [x] Phase 0 cost-management documentation added.
- [x] Phase 0 screenshots uploaded.

### Upcoming Phases

- [ ] Complete GitHub project documentation.
- [ ] AWS fundamentals and architecture.
- [ ] VPC and networking labs.
- [ ] S3 and CloudFront deployment.
- [ ] Authentication and authorization.
- [ ] Serverless backend development.
- [ ] Database integration.
- [ ] Event-driven architecture.
- [ ] Traditional AWS compute architecture.
- [ ] High availability and disaster recovery.
- [ ] Security and monitoring.
- [ ] Infrastructure as Code and CI/CD.
- [ ] Final deployment, testing, and portfolio documentation.

## 10. Documentation

Project documentation will be maintained in the `documentation/` directory.

It will include:

- Architecture diagrams.
- AWS service explanations.
- Implementation guides.
- Screenshots and deployment evidence.
- Security configurations.
- Cost management records.
- Disaster recovery procedures.

Every major implementation stage will be documented with its purpose, architecture, configuration, verification steps, screenshots, and cleanup procedure.

## 11. Disclaimer

This repository is an educational and portfolio project.

AWS resources and services are subject to their respective pricing, eligibility requirements, service limits, and regional availability.

No AWS resource should be assumed to be free solely because it is used for educational purposes.

---

**Project:** Scholarship Cloud Platform  
**Cloud Provider:** Amazon Web Services (AWS)  
**Primary Learning Goal:** AWS Solutions Architect – Associate  
**Repository:** scholarship-cloud-platform