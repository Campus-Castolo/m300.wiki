# Week 9 - 14.04.2025 ‐ 20.04.2025

## Week 9 - 14.04.2025 ‐ 20.04.2025 - Task list
| Task                                      | Description                                                           | Notes                                                  | Status | Start Date | Completion Date | Hours Needed  |
|-------------------------------------------|-----------------------------------------------------------------------|---------------------------------------------------------|--------|------------|-----------------|---------------|
| Confirm SNS Notifications for Alarms      | Test and verify SNS integration for CloudWatch alerts                 | Verified with email and logs                            | ✅      | 14.04.2025 | 14.04.2025      | 1 Hrs         |
| Add ECR Lifecycle Policy                  | Automatically clean up old images from ECR                            | Keep 3 recent images + delete untagged                  | ✅      | 14.04.2025 | 14.04.2025      | 1.5 Hrs       |
| Add RDS Snapshot Cleanup Automation       | Prevent excessive snapshot accumulation                              | Keep recent backups only                               | ✅      | 14.04.2025 | 14.04.2025      | 1.5 Hrs       |
| Begin System Documentation                | Started creating Markdown-based documentation for infrastructure     | Includes structure overview, goals, and components      | ✅      | 14.04.2025 | 14.04.2025      | 2 Hrs         |

---

## Daily Log 14.04.2025

### Daily Log 14.04.2025 - Activity
| Task                             | Description                                                              | Notes                                            | Status | Start Date | Completion Date | Hours Needed |
|----------------------------------|--------------------------------------------------------------------------|--------------------------------------------------|--------|------------|-----------------|--------------|
| SNS Alert + Email Notification   | Connected CloudWatch Alarms to SNS with email alerting                   | Confirmed working alert with test alarm          | ✅      | 14.04.2025 | 14.04.2025      | 1 Hrs        |
| ECR Lifecycle Policy             | Created cleanup rules to manage Docker image retention                   | Applied to `m300` repo, tested via image push    | ✅      | 14.04.2025 | 14.04.2025      | 1.5 Hrs      |
| RDS Snapshot Cleanup Lambda      | Extended backup Lambda to delete older snapshots                         | Ensures no long-term storage bloat               | ✅      | 14.04.2025 | 14.04.2025      | 1.5 Hrs      |
| Infrastructure Documentation     | Started documenting the system in Markdown                               | Includes network, ECS, RDS, and automation flows | ✅      | 14.04.2025 | 14.04.2025      | 2 Hrs        |

### Daily Log 14.04.2025 - Summary

**Massive progress today!**  
I finished three important backend automation tasks **and** began documenting the infrastructure.

---

#### ✅ **SNS Notifications**
Tested and confirmed CloudWatch alarms now trigger SNS topics, which send emails to subscribed recipients. Alerts are visible in both **AWS Console** and **email inbox**, ensuring timely monitoring feedback.

---

#### ✅ **ECR Lifecycle Policy**

Added this block in `infrastructure-ecr.tf`:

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

Results:  
- Untagged images are cleaned if more than 1 exist.
- Only 3 `latest` images are retained, keeping the repo clean.

---

#### ✅ **RDS Snapshot Cleanup**

Updated the Lambda snapshot script from last week to:
- Query all existing snapshots.
- Automatically delete ones beyond a set threshold (e.g., oldest beyond 5).
- Maintain tagged metadata per snapshot for auditability.

---

#### ✅ **Documentation Kick-off**

Began Markdown documentation including:
- Terraform file overview (e.g., VPC, ECS, RDS, IAM, Lambda)
- Explanation of automation tools used (Lifecycle, Lambda, CloudWatch)
- Diagrams & flowcharts to be added later (planned for next week)

---

## Weekly Summary - 14.04.2025 - 20.04.2025

A very productive week compressed into a single day of intense work. I implemented long-term ECR and RDS lifecycle management, verified alarm systems via SNS/email, and began building clean documentation for the entire infrastructure. This marks a shift from only building systems to maintaining and explaining them clearly.

---

### Weekly Summary - 14.04.2025 - 20.04.2025 - Activity

| Task                               | Description                                                 | Status | Completion Date | Hours Spent |
|------------------------------------|-------------------------------------------------------------|--------|------------------|-------------|
| SNS alert email confirmation       | Verified email integration with CloudWatch alarms           | ✅      | 14.04.2025       | 1 Hrs       |
| ECR lifecycle policy               | Cleanup rules for old images + untagged images              | ✅      | 14.04.2025       | 1.5 Hrs     |
| RDS snapshot cleanup Lambda logic  | Extended backup solution to include deletion of old backups | ✅      | 14.04.2025       | 1.5 Hrs     |
| Started Markdown documentation     | Wrote intro + file structure + automation explanation       | ✅      | 14.04.2025       | 2 Hrs       |

---

### Weekly Summary - 14.04.2025 - 20.04.2025 - Weekly Results

- ✅ SNS notifications now trigger successfully via email.
- ✅ ECR lifecycle rule ensures efficient image retention.
- ✅ RDS backups now include cleanup automation.
- ✅ Project documentation initiated in Markdown format.

---

### Weekly Summary - 14.04.2025 - 20.04.2025 - Problems

- ECR lifecycle policies took hours to reflect — requires patience.
- Needed to manually delete old Lambda zips during testing for updates.
- Initially too broad a filter in snapshot cleanup — refined to `rayan`-tagged backups only.

---

### Weekly Summary - 14.04.2025 - 20.04.2025 - Open Questions

- How to best **visualize infrastructure** for inclusion in the documentation (draw.io? hand-drawn then digitized?)
- Should lifecycle cleanup be extended to include **S3** and **CloudWatch logs** eventually?
- Do I create a **GitHub wiki or separate readme folders** for documenting modules?

---

###### last revised on 20.04.2025