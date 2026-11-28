# AWS Resource Tagging Standard

## 1. Overview

This document defines the resource tagging standard for the Scholarship Cloud Platform.

AWS resource tags are key-value pairs used to identify, organize, manage, and track AWS resources.

A consistent tagging strategy will help with resource identification, cost allocation, environment separation, and infrastructure cleanup.

This standard will be applied to supported AWS resources created throughout the project.

## 2. Standard Project Tags

The following tags will be used for project resources wherever supported.

| Tag Key         | Example Value              | Description                         |
|---              |---                         |---                                  |
| `Project`       | `ScholarshipCloudPlatform` | Identifies resources belonging to the project |
| `Environment`   | `Lab`                      | Identifies the deployment environment |
| `ManagedBy`     | `CloudFormation`           | Identifies the infrastructure management method |
| `Purpose`       | `NetworkingLab`            | Describes the resource's purpose |
| `Lifecycle`     | `Temporary`                | Indicates the expected resource lifecycle |

## 3. Tagging Rules

The following rules apply:

1. Use the exact tag keys defined in this document.
2. Apply project tags to all supported project resources.
3. Use `Lab` for temporary learning experiments.
4. Use `Dev` for development resources.
5. Use `Production` only for resources explicitly deployed as production infrastructure.
6. Use `CloudFormation` for resources managed through CloudFormation.
7. Use `Terraform` for resources managed through Terraform.
8. Use `Manual` for resources created and managed manually.
9. Use descriptive values for the `Purpose` tag.
10. Never store passwords, access keys, personal information, or other secrets in tags.

## 4. Environment Values

| Environment  | Intended Use                                  |
|---           |---                                            |
| `Lab`        | Temporary AWS experiments and certification practice |
| `Dev`        | Application development and integration testing |
| `Production` | Final production deployment, if implemented |

The project will primarily use the `Lab` environment during its initial development stages.

## 5. Resource Lifecycle Management

The `Lifecycle` tag helps identify resources that require cleanup.

| Value         | Meaning                                |
|---            |---                                     |
| `Temporary`   | Resource should be removed after its lab or experiment |
| `Persistent`  | Resource is intentionally retained     |
| `Review`      | Resource requires a decision before cleanup |

Before deleting any resource, its dependencies and purpose must be checked.

## 6. Cost Allocation

User-defined cost allocation tags will be activated through AWS Billing and Cost Management after the corresponding tags have been applied to AWS resources.

The planned cost allocation tag keys are:

- `Project`
- `Environment`
- `Purpose`

These tags will help organize eligible AWS costs in Cost Explorer.



## 7. Tagging During Infrastructure Deployment

Tags will be applied when resources are created whenever the relevant AWS service supports this.

For CloudFormation deployments, resource tags will be defined in the infrastructure templates where supported.

For manually created resources, tags will be applied through the AWS Management Console or another supported AWS method.

The tagging standard will be used throughout the following project areas:

- Networking
- Compute
- Storage
- Databases
- Security
- Monitoring
- Application infrastructure



## 9. Screenshots and Evidence

Screenshots will be added as the tagging system is implemented.

Directory:

`documentation/screenshots/phase-0/04-cost-management/`


---

**Project:** Scholarship Cloud Platform  
**Document:** AWS Resource Tagging Standard  
**Phase:** Phase 0 – AWS Account Setup and Cost Management  
**Status:** Standard Defined