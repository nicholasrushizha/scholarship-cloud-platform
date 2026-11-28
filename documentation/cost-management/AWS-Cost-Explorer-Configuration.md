# AWS Cost Explorer Configuration

## 1. Overview

AWS Cost Explorer is configured to provide visibility into the costs and usage associated with the Scholarship Cloud Platform.

It helps monitor AWS spending, identify services contributing to costs, and understand how resource usage affects the project's monthly expenditure.

Cost Explorer will be used throughout the project to review spending after completing individual AWS labs and infrastructure deployments.

## 2. Configuration Details

| Setting                   | Configuration |
|       ---                 |      ---      |
| Service                   | AWS Cost Explorer |
| AWS account plan          | Paid          |
| Project infrastructure region| Europe (Stockholm) – `eu-north-1` |
| Cost Explorer status      | Enabled      |
| Dashboard accessibility   | Verified     |
| Spending data             | Visible      |

## 3. Cost Analysis

Cost Explorer provides several ways to examine AWS expenditure.

The project will use the following analysis options:

- **Date range:** Month-to-date, to review spending during the current month.
- **Granularity:** Daily, to observe changes in expenditure over time.
- **Group by Service:** To identify which AWS services contribute to total spending.
- **Region:** To investigate costs associated with different AWS regions.
- **Usage type:** To investigate the specific activities generating charges.

These options will help identify unexpected costs and evaluate the financial impact of individual project components.

## 4. Cost Management Strategy

Cost Explorer will be used alongside AWS Budgets and Cost Anomaly Detection.

| Tool                            | Purpose                              |     Status                  |
|---                              |---                                   |                         --- |
| AWS Budgets                     | Monitor spending against the $5 monthly target | Configured        |
| Budget Alerts                   | Notify at $1, $3 and $5              | Configured                  |
| Cost Anomaly Detection          | Identify unusual spending patterns   | Configured                  |
| AWS Free Tier Monitoring        | Monitor eligible Free Tier usage     | Configured                  |
| AWS Cost Explorer               | Analyse spending by service and other dimensions | Enabled and verified |

## 5. Project Usage

Cost Explorer will be used at the following stages:

1. Before major infrastructure deployments, to understand potential cost implications.
2. After completing AWS labs, to inspect the services contributing to expenditure.
3. During resource cleanup, to identify unexpected or continuing costs.
4. At the end of each project phase, to review overall spending.
5. During final documentation, to prepare a project cost analysis.

## 6. Screenshots and Evidence

Screenshots are maintained in:

`documentation/screenshots/phase-0/04-cost-management/`

| Screenshot                       | Description                                     |
|---                               |---                                              |
| `10-cost-explorer-dashboard.png` | Cost Explorer dashboard displaying AWS spending |


## 7. Important Considerations

Cost Explorer is not a real-time spending monitor.

AWS cost and usage information is generally updated at least once every 24 hours. Newly created resources and recent usage may therefore take time to appear.

Cost Explorer is an analysis tool. It does not automatically stop resources or prevent additional charges.

AWS Budgets, Cost Anomaly Detection, and manual resource reviews remain important parts of the project's cost-control strategy.

## 8. Verification Record

| Verification item         | Result      |
|---                        |---          |
| Cost Explorer opened successfully | Yes |
| Cost Explorer enabled     | Yes         |
| Spending data visible     | Yes         |
| Dashboard reviewed        | Yes         |
| Spending grouped by service |Yes         |
| Screenshots saved         | Yes         |

---

**Project:** Scholarship Cloud Platform  
**Document:** AWS Cost Explorer Configuration  
**Phase:** Phase 0 – AWS Account Setup and Cost Management  
**Status:** Completed