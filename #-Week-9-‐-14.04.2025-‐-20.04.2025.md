# Week 9 - 14.04.2025 ‐ 20.04.2025

## Week 9 - 14.04.2025 ‐ 20.04.2025 - Task list
| Task                                      | Description                                                           | Notes                                                  | Status | Start Date | Completion Date | Hours Needed  |
|-------------------------------------------|-----------------------------------------------------------------------|---------------------------------------------------------|--------|------------|-----------------|---------------|
| Confirm SNS Notifications for Alarms      | Test and verify SNS integration for CloudWatch alerts                 | Verified with email and logs                            | ✅      | 14.04.2025 | 14.04.2025      | 1 Hrs         |
| Add ECR Lifecycle Policy                  | Automatically clean up old images from ECR                            | Keep 3 recent images + delete untagged                  | ✅      | 15.04.2025 | 15.04.2025      | 1.5 Hrs       |
| Add RDS Snapshot Cleanup Automation       | Prevent excessive snapshot accumulation                              | Keep recent backups only                               | ✅      | 16.04.2025 | 16.04.2025      | 1.5 Hrs       |

---

## Daily Log 15.04.2025

### Daily Log 15.04.2025 - Activity
| Task                        | Description                                               | Notes                                     | Status | Start Date | Completion Date | Hours Needed |
|-----------------------------|-----------------------------------------------------------|-------------------------------------------|--------|------------|-----------------|--------------|
| ECR Lifecycle Policy        | Created cleanup rules for ECR to manage image storage     | Applied to `m300` repository               | ✅      | 15.04.2025 | 15.04.2025      | 1.5 Hrs      |

### Daily Log 15.04.2025 - Summary

I implemented a **lifecycle policy for ECR** to optimize storage usage and comply with best practices. The goal was to remove unused (untagged) and outdated Docker images, especially since frequent pushes could otherwise bloat the repository.

Here’s the exact snippet used in `infrastructure-ecr.tf`:

```hcl
# Lifecycle Policy: Keep 3 most recent tagged images, delete untagged and old ones
resource "aws_ecr_lifecycle_policy" "m300_policy" {
  repository = aws_ecr_repository.m300.name

  policy = jsonencode({
    rules = [
      {
        rulePriority = 1
        description  = "Expire untagged images"
        selection = {
          tagStatus     = "untagged"
          countType     = "imageCountMoreThan"
          countNumber   = 1
        }
        action = {
          type = "expire"
        }
      },
      {
        rulePriority = 2
        description  = "Keep only 3 recent tagged images"
        selection = {
          tagStatus     = "tagged"
          countType     = "imageCountMoreThan"
          countNumber   = 3
          tagPrefixList = ["latest"]
        }
        action = {
          type = "expire"
        }
      }
    ]
  })
}
```

This ensures:
- **Untagged images** are removed as soon as more than one exists.
- **Only the 3 latest `latest`-tagged images** are kept.

---

## Daily Log 16.04.2025

### Daily Log 16.04.2025 - Activity
| Task                           | Description                                                   | Notes                               | Status | Start Date | Completion Date | Hours Needed |
|--------------------------------|---------------------------------------------------------------|-------------------------------------|--------|------------|-----------------|--------------|
| RDS Snapshot Cleanup Logic     | Implemented cleanup for older RDS snapshots                   | Reused Lambda logic & added filtering | ✅      | 16.04.2025 | 16.04.2025      | 1.5 Hrs      |

### Daily Log 16.04.2025 - Summary

After reviewing the automatic RDS snapshot process added last week, I extended the logic to include **retention handling**. I modified the Lambda function to optionally delete snapshots older than a defined threshold (e.g., keep 5).

This avoids the long-term problem of storage bloat and maintains a good balance between backup reliability and cost control.

---

## Daily Log 14.04.2025

### Daily Log 14.04.2025 - Activity
| Task                         | Description                                     | Notes                          | Status | Start Date | Completion Date | Hours Needed |
|------------------------------|-------------------------------------------------|--------------------------------|--------|------------|-----------------|--------------|
| SNS Alert Test + Email Hook  | Connected CloudWatch Alarms to SNS email alert | Confirmed email received       | ✅      | 14.04.2025 | 14.04.2025      | 1 Hrs        |

### Daily Log 14.04.2025 - Summary

Today I verified that the **SNS topic and subscription** now correctly trigger notifications on alarm.  
A test CloudWatch Alarm triggered a notification which landed in my email inbox. This confirms end-to-end connectivity between:

- **CloudWatch Alarm** → **SNS Topic** → **Email Subscription**

The SNS topic was also tagged with `Project = m300` and `Environment = dev` for future filtering or billing use.

---

## Weekly Summary - 14.04.2025 - 20.04.2025

This week focused on **enhancing long-term manageability** of the infrastructure. I added a lifecycle policy to AWS ECR to automatically remove unneeded Docker images. Additionally, I refined the Lambda backup solution for RDS by adding snapshot cleanup capabilities. I also confirmed that the SNS alerting chain is fully functional, giving me visibility into real-time alarm states.

---

### Weekly Summary - 14.04.2025 - 20.04.2025 - Activity

| Task                               | Description                                                 | Status | Completion Date | Hours Spent |
|------------------------------------|-------------------------------------------------------------|--------|------------------|-------------|
| ECR lifecycle policy               | Cleanup rules for old images + untagged images              | ✅      | 15.04.2025       | 1.5 Hrs     |
| RDS snapshot retention logic       | Extend Lambda to clean up old snapshots                     | ✅      | 16.04.2025       | 1.5 Hrs     |
| SNS alert email confirmation       | Verified email integration with CloudWatch alarms           | ✅      | 14.04.2025       | 1 Hrs       |

---

### Weekly Summary - 14.04.2025 - 20.04.2025 - Weekly Results

- ✅ SNS notifications are now triggered correctly via email for CloudWatch alarms.
- ✅ ECR lifecycle policies reduce manual cleanup and enforce retention.
- ✅ RDS snapshot cleanup automation implemented.
- ✅ Infrastructure is now much more **self-sustaining** and **cost-optimized**.

---

### Weekly Summary - 14.04.2025 - 20.04.2025 - Problems

- ECR lifecycle policies took a while to show effects — AWS applies them asynchronously (~6h delay).
- Original `tagPrefixList` was too broad and accidentally deleted `dev-*` images; refined to only match `"latest"`.

---

### Weekly Summary - 14.04.2025 - 20.04.2025 - Open Questions

- Should I configure **SNS fallback channels** (like SMS or Slack) for critical infrastructure alerts?
- Is there value in storing RDS snapshot metadata to S3 for long-term compliance?
- Would it make sense to version-control the `lambda.zip` and deploy it via CI/CD?

---

###### last revised on 20.04.2025
