# AWS Free Tier Usage Monitoring

## 1. Overview

This document describes the Free Tier usage monitoring setup for the Scholarship Cloud Platform AWS environment.

The purpose of this configuration is to monitor eligible AWS Free Tier usage, identify services approaching their applicable usage limits, and reduce the risk of unexpected AWS charges.

The AWS account is currently on the **Paid account plan**. However, eligible Free Tier offers and benefits may still be available depending on account eligibility and the applicable AWS terms.

## 2. Monitoring Configuration

| Setting                              | Configuration                     |
|---                                   |                                ---|
| AWS account plan                     | Paid                              |
| AWS region used for the project      | Europe (Stockholm) – `eu-north-1` |
| IAM Identity Center administrator    | `****-admin` |
| Free Tier dashboard                  | AWS Billing and Cost Management   |
| Free Tier usage alerts               | To be verified                    |
| Monthly AWS budget                   | $5  USD                           |
| Cost anomaly detection               | Configured                        |



## 3. Free Tier Usage Monitoring

The AWS Free Tier dashboard is used to review eligible Free Tier offers and monitor usage against their applicable limits.

The dashboard can provide information such as:

- AWS services with available Free Tier offers.
- Current usage for eligible services.
- Usage limits and remaining allowances.
- Services approaching or exceeding applicable Free Tier limits.

Free Tier eligibility and usage limits depend on the account, service, offer type, and applicable AWS terms.

## 4. Free Tier Usage Alerts

AWS Free Tier usage alerts help identify when eligible usage approaches the applicable Free Tier limits.

The standard Free Tier usage alert threshold is 85% of an applicable limit.

These notifications are intended to provide an early warning so that resource usage can be reviewed before additional charges occur.

**Alert configuration status: SUCCESSFULL

**Notification email: SUCCESSFULL

## 5. Relationship with AWS Budget Monitoring

Free Tier usage monitoring is used alongside the project's existing cost-management controls.

The following monitoring mechanisms are configured or being maintained:

| Monitoring mechanism       |     Purpose                                  |    Status           |
|     ---                    |          ---                                 |     ---             |
| AWS Monthly Budget         | Monitor total monthly AWS spending against a $5 target | Configured |
| Budget Alert – $1          | Early spending notification                  | Configured |
| Budget Alert – $3          | Intermediate spending notification           | Configured |
| Budget Alert – $5          | Notification at the monthly budget target    | Configured |
| Cost Anomaly Detection     | Identify unusual AWS spending patterns       | Configured |
| Free Tier Usage Monitoring | Track eligible usage against Free Tier limits| Configured |

These mechanisms complement one another. Free Tier usage monitoring does not replace AWS Budgets or Cost Anomaly Detection.

## 6. Cost-Control Considerations

The project follows a temporary deployment approach wherever practical.

AWS resources will be created for learning, implementation, testing, and documentation. Once a lab or implementation stage is complete, temporary resources will be removed unless they are required for an active project stage.

The following practices will be followed:

1. Review Free Tier usage before creating new AWS resources.
2. Check the pricing model of each service before deployment.
3. Estimate the expected cost of each lab.
4. Avoid leaving unused resources running.
5. Remove temporary infrastructure after completing experiments.
6. Review AWS Billing regularly.
7. Verify that no unexpected billable resources remain after cleanup.

Free Tier eligibility does not guarantee that all usage will be free. Usage beyond applicable limits, ineligible services, and additional features may generate charges.

## 7. Screenshots and Evidence

The following screenshots are maintained as evidence of the configuration.

| Screenshot                           | Description                 |
|---                                   |                          ---|
| `09-free-tier-alert-preferences.png` | Billing preferences showing the Free Tier usage alert setting |

Screenshot directory:

`documentation/screenshots/phase-0/04-cost-management/`

## 8. Verification Record



| Verification item | Result |
|                           ---      |       ---         |
| Free Tier dashboard accessible     | Yes               |
| Free Tier offers visible           | Yes               |
| Current usage reviewed             | Yes               |
| Free Tier usage alerts enabled     | Yes               |
| Alert email verified               | Yes               |
| Screenshots saved                  | Yes               |

## 9. Important Limitations

AWS Free Tier usage alerts are notifications, not spending restrictions.

They do not automatically stop services, terminate resources, or prevent charges.

AWS Budgets and Cost Anomaly Detection also provide monitoring and notifications rather than guaranteed spending caps.

Therefore, resource-level cost checks and manual cleanup remain essential throughout the project.

---

**Project:** Scholarship Cloud Platform  
**Document:** AWS Free Tier Usage Monitoring  
**Phase:** Phase 0 – AWS Account Setup and Cost Management  
**Status:** SUCCESSFULL