# AWS Resource Cleanup and Cost Verification Procedure

## 1. Overview

This document defines the resource cleanup and cost verification procedure for the Scholarship Cloud Platform.

The project uses temporary AWS infrastructure for learning, experimentation, implementation, and certification preparation.

To reduce unnecessary expenditure, temporary resources must be reviewed and removed when they are no longer required.

This procedure applies to all AWS labs and project deployments.

## 2. Cost-Control Rules

Before creating AWS resources:

1. Identify the AWS services required.
2. Review the pricing model of each service.
3. Estimate the expected cost and deployment duration.
4. Check applicable Free Tier eligibility and usage limits.
5. Identify dependent resources that may generate additional charges.
6. Apply the project tagging standard wherever supported.
7. Record the resources in the project resource ledger.

No resource should be deployed without understanding its purpose and potential cost.

## 3. Resource Tracking

Each AWS lab must maintain a record of the resources it creates.

The resource record should contain:

| Field           | Description                      |
|---              |---                               |
| Resource name   | Name assigned to the AWS resource |
| AWS service     | Service providing the resource   |
| Resource ID     | AWS resource identifier          |
| Region          | AWS region where it was created  |
| Purpose         | Reason the resource was deployed |
| Environment     | Lab, Dev, or Production          |
| Lifecycle       | Temporary, Persistent, or Review |
| Creation date   | Date the resource was created    |
| Cleanup status  | Pending, Completed, or Retained  |

Resource records will be maintained in the project's cost-tracking directory.

## 4. General Cleanup Procedure

After completing an AWS lab:

1. Review the lab documentation and identify all resources created.
2. Check whether any resources are shared with other project components.
3. Identify dependencies and deletion requirements.
4. Back up any required configuration, source code, data, or screenshots.
5. Delete temporary resources in the appropriate order.
6. Verify that the resources were successfully removed.
7. Check for associated resources that may remain.
8. Review AWS Billing and Cost Explorer for unexpected charges.
9. Update the resource ledger and cleanup checklist.

Persistent resources must not be deleted without confirming that they are no longer required.

## 5. Service-Specific Cleanup Checklist

The following checklist identifies common resources that may need separate cleanup.

### 5.1 Compute

- [ ] EC2 instances
- [ ] Unattached EBS volumes
- [ ] Unneeded EBS snapshots
- [ ] Elastic IP addresses
- [ ] Auto Scaling groups
- [ ] Launch templates
- [ ] Load balancers
- [ ] Target groups

### 5.2 Networking

- [ ] NAT Gateways
- [ ] Unused Elastic IP addresses
- [ ] Unused VPCs
- [ ] Subnets
- [ ] Route tables
- [ ] Internet Gateways
- [ ] VPC endpoints
- [ ] Unused security groups
- [ ] Unused network ACLs

Networking resources must be checked for dependencies before deletion. For example, NAT Gateways and certain public IPv4 addresses can generate charges while they exist.

### 5.3 Storage

- [ ] Unneeded S3 buckets
- [ ] Objects inside S3 buckets
- [ ] Object versions in versioned buckets
- [ ] Delete markers where applicable
- [ ] Unneeded EFS file systems
- [ ] Unneeded EFS backups

An S3 bucket cannot be deleted while it contains objects or versions. Versioned buckets require additional cleanup.

### 5.4 Databases

- [ ] RDS database instances
- [ ] RDS database clusters
- [ ] Unneeded automated backups
- [ ] Manual snapshots
- [ ] Unused database subnet groups
- [ ] Unused database parameter groups

Before deleting databases, confirm whether data must be retained or backed up.

### 5.5 Serverless and Application Services

- [ ] Unused Lambda functions
- [ ] API Gateway APIs and stages
- [ ] Unused DynamoDB tables
- [ ] SQS queues
- [ ] SNS topics and subscriptions
- [ ] EventBridge rules and schedules
- [ ] Unused Step Functions state machines

Check for active integrations, schedules, and event sources before removing these resources.

### 5.6 Monitoring and Security

- [ ] Unneeded CloudWatch log groups
- [ ] Unused CloudWatch alarms
- [ ] Unneeded dashboards
- [ ] Unused CloudTrail trails
- [ ] Unneeded KMS keys, following their required deletion process
- [ ] Unused Secrets Manager secrets
- [ ] Unused AWS WAF resources

Some security and monitoring resources may have retention periods, ongoing charges, or deletion constraints.

### 5.7 DNS and Content Delivery

- [ ] Unneeded CloudFront distributions
- [ ] Unused Route 53 hosted zones
- [ ] Unneeded DNS records
- [ ] Unused health checks
- [ ] Unneeded SSL/TLS certificates

CloudFront distributions may require disabling before deletion. Hosted zones and domain registrations must be reviewed carefully before removal.

## 6. Infrastructure as Code Cleanup

Where resources are deployed through CloudFormation or Terraform, the corresponding infrastructure definitions should be used to manage cleanup.

For CloudFormation:

1. Identify the relevant stack.
2. Check its resources and dependencies.
3. Confirm that no required resources will be deleted.
4. Back up any required data.
5. Delete the stack.
6. Verify that the stack reaches the `DELETE_COMPLETE` state.
7. Investigate any resources that failed to delete.

For Terraform:

1. Review the Terraform state.
2. Inspect the planned changes.
3. Confirm that only intended temporary resources will be destroyed.
4. Run the appropriate destruction operation.
5. Verify the resources have been removed.

Infrastructure definitions and state-management requirements must be preserved appropriately.

## 7. Cost Verification After Cleanup

After deleting temporary infrastructure:

1. Check the AWS Console for remaining resources.
2. Review the relevant AWS service dashboards.
3. Check AWS Billing and Cost Explorer.
4. Compare spending with the previous review.
5. Investigate any unexpected charges.
6. Record the final cleanup status.

Cost Explorer data may take time to reflect recently deleted resources. Therefore, an immediate absence of updated costs does not prove that no charges were incurred.

## 8. Project Cost Monitoring

The following controls support the cleanup procedure:

| Control                 | Purpose                         |
|---                      |---                              |
| Monthly AWS Budget      | Monitor spending against the $5 monthly target |
| Budget Alerts           | Notify at $1, $3 and $5         |
| Cost Anomaly Detection  | Identify unusual spending       |
| Free Tier Monitoring    | Track eligible usage against Free Tier limits |
| Cost Explorer           | Analyse service-level spending  |
| Resource Tags           | Identify project resources and their lifecycle |



## 9. Cleanup Verification Record

Each completed lab should maintain the following record:

| Verification item              | Status     |
|---                             |---         |
| Resources identified           | [Yes / No] |
| Required data backed up        | [Yes / No  |
| Temporary resources deleted    | [Yes / No  |
| Dependent resources checked    | [Yes / No] |
| Remaining resources reviewed   | [Yes / No] |
| Billing reviewed               | [Yes / No] |
| Cost ledger updated            | [Yes / No] |
| Screenshots and documentation saved | [Yes / No] |

## 10. Important Safety Considerations

- Never delete resources without checking their dependencies.
- Never delete resources belonging to another project or service.
- Do not remove account-level security and billing configurations as part of ordinary lab cleanup.
- Do not delete required backups before confirming data-retention requirements.
- Review resources in every region where project resources have been deployed.
- Remember that AWS charges may continue to appear after resource deletion because billing data is not instantaneous.

---

**Project:** Scholarship Cloud Platform  
**Document:** AWS Resource Cleanup and Cost Verification Procedure  
**Phase:** Phase 0 – AWS Account Setup and Cost Management  
**Status:** Procedure Established