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
# Catching Up After a Week of Sickness

Today, I had a lot of catching up to do, especially since I was sick for an entire week. One of the key tasks I completed was finalizing the workflow I initially pushed to the repository in **week 3** and making the necessary adjustments. This process turned out to be quite a hassle, and I'll explain why below.

After successfully pushing the modified Docker image, I implemented a **helper script** for semantic tagging based on Git commit messages. This script ensures that versioning follows a structured format:

- **[M] = MAJOR** → `1.0.0` → `2.0.0`
- **[m] = minor** → `1.1.0` → `1.2.0`
- **[p] = patch** → `1.1.1` → `1.1.2`

Example:
If I have a Docker image named `docker-image-name` with the version `1.0.0`, and I commit a change to the `main` branch with the message:



### Daily Log 17.03.2025 - Daily Results

### Daily Log 17.03.2025 - Problems

### Daily Log 17.03.2025 - Used Resources

### Daily Log 17.03.2025 - Exercise