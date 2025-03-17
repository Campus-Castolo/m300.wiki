# Week 3 - 17.03.2025 ‐ 23.03.2025

## Week 5 - 17.03.2025 ‐ 23.03.2025 - Task list
| Task                                                           | Description                                                               | Notes                                    | Status | Start Date | Completion Date | Hours Needed |
|----------------------------------------------------------------|---------------------------------------------------------------------------|------------------------------------------|--------|------------|-----------------|--------------|
| Workflow pushing wordpress docker image into AWS ECR           | Implement a basic workflow for container image deployment                 | Validate successful push to AWS ECR      | ✅      | 17.03.2025 | 17.03.2025      | 2 Hrs        |
| Semantic Tagging of Docker Image                               | Implement a script that semantically tags ECR Image upon successful build | Modify Workflow and Create Helper Script | ✅      | 17.03.2025 | 17.03.2025      | 2 Hrs        |
| Using Docker Image in a ECS Task and make it accessible        | Making the WordPress Accessible over the internet (Publicly)              | ---                                      | 🛠️      | ---        | ---             | ---          |
| Implementing a Terraform file for test                         | Terraform for automatic setup of EC2 instance to test out capability      | This is a test                           | ❌      | ---        | ---             | ---          |
| Implementing Terraform file for automated setup Infrastructure | Setup automated infrastructure by utilizing Terraform, VPC, RDS etc.      | ---                                      | ❌      | ---        | ---             | ---          |

---

## Daily Log 17.03.2025
The daily activities of 17.03.2025

### Daily Log 17.03.2025 - Activity
| Task                                                           | Description                                                               | Notes                                    | Status | Start Date | Completion Date | Hours Needed |
|----------------------------------------------------------------|---------------------------------------------------------------------------|------------------------------------------|--------|------------|-----------------|--------------|
| Workflow pushing wordpress docker image into AWS ECR           | Implement a basic workflow for container image deployment                 | Validate successful push to AWS ECR      | ✅      | 17.03.2025 | 17.03.2025      | 2 Hrs        |
| Semantic Tagging of Docker Image                               | Implement a script that semantically tags ECR Image upon successful build | Modify Workflow and Create Helper Script | ✅      | 17.03.2025 | 17.03.2025      | 2 Hrs        |

### Daily Log 17.03.2025 - Summary
Weekly Update

Today, I had significant catching up to do, as I was out sick for the entirety of last week.

Workflow Completion and Adjustments

I successfully completed and adjusted the workflow initially pushed to the repository in Week 3. This process was challenging, and I'll elaborate on the difficulties below.

Docker Image and Semantic Versioning

After pushing the modified Docker image, I implemented a helper script that automatically manages semantic tagging based on specific Git commit messages:

```Text
[M] = Major: Updates from 1.0.0 → 2.0.0
[m] = Minor: Updates from 1.1.0 → 1.2.0
[p] = Patch: Updates from 1.1.1 → 1.1.2
```

Example:If the current Docker image version is 1.0.0 and I commit to the main branch with the message:
```Text
new release [M]
```
This triggers the workflow, building and pushing a new Docker image to ECR, updating the version to 2.0.0.

However, this implementation encountered a minor issue, which I'll detail further below.



### Daily Log 17.03.2025 - Daily Results

### Daily Log 17.03.2025 - Problems

### Daily Log 17.03.2025 - Used Resources

### Daily Log 17.03.2025 - Exercise