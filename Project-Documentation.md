# Project Concept – Automated Cloud Deployment Pipeline with Infrastructure as Code

## 1. Project Objective and Scope

### 🎯 Objective

This project aims to implement a robust, fully automated cloud deployment pipeline leveraging Infrastructure as Code (IaC) principles. The pipeline is initiated by a GitHub Actions workflow that responds to commits on the `main` branch. Upon execution, it builds a Docker container image, tags it semantically based on the associated Git tag, and pushes it to Amazon Elastic Container Registry (ECR). Terraform then provisions the required cloud infrastructure on AWS, deploying the containerized application ...

### 📦 Scope

✅ Implementation of a GitHub Actions CI/CD pipeline  
✅ Semantic Docker image tagging based on Git tags  
✅ Docker image build and push to AWS ECR  
✅ Infrastructure provisioning using Terraform  
✅ ECS Fargate deployment of the containerized application  
✅ Integration with RDS (MySQL) for backend persistence  
✅ Monitoring and alerting with Amazon CloudWatch  
✅ Secure deployment using IAM roles and policy enforcement  

---

## 2. Cloud Architecture

### ☁️ Utilized Cloud Services

| Component               | Description                                                              |
|------------------------|--------------------------------------------------------------------------|
| **Amazon ECR**         | Stores versioned Docker container images                                 |
| **ECS Fargate**        | Runs containers serverlessly, abstracting away node management           |
| **ALB (Load Balancer)**| Routes traffic to ECS tasks with health checks                           |
| **Amazon RDS**         | Hosts MySQL database backend with automated backups and scalability      |
| **CloudWatch**         | Centralized logging, metric collection, and alerting                     |
| **IAM**                | Enforces least-privilege access control across services                   |

### 🖼️ Cloud Architecture Diagram  
![image](https://github.com/user-attachments/assets/54b40ead-7907-434f-9ee7-36f449eedb9d)

---

## 3. GitHub Actions Workflow

| Step                         | Description                                                       |
|-----------------------------|-------------------------------------------------------------------|
| Trigger                     | Push to `main` branch                                              |
| Docker Build                | Builds the application into a container                           |
| Semantic Versioning         | Extracts tag version from Git and applies it to the image         |
| Push to ECR                 | Authenticates and uploads the image to AWS                        |
| Terraform Deploy            | Initiates Terraform to apply the current infrastructure state     |

### 🖼️ GitHub Actions Workflow Diagram  
![image](https://github.com/user-attachments/assets/091de625-1d1b-42b6-8930-2d93376a5208)

---

## 4. Terraform Infrastructure Orchestration

Terraform modules are logically segmented to mirror the layered architecture of a cloud-native application. Each `.tf` file encapsulates a specific functional area:

| File Name                          | Description                                                        |
|-----------------------------------|--------------------------------------------------------------------|
| `provider.tf`                     | Declares the AWS provider and required backend                     |
| `terraform.tfvars`               | Contains variable values (e.g., VPC CIDR, instance sizes)          |
| `variables.tf`                   | Defines input variables and types                                  |
| `infrastructure-vpc.tf`          | Provisions a VPC and subnet structure                              |
| `infrastructure-sec.tf`          | Security groups and ingress/egress policies                        |
| `infrastructure-alb.tf`          | Configures the Application Load Balancer                           |
| `infrastructure-ecr.tf`          | Creates the Elastic Container Registry                             |
| `infrastructure-ecs.tf`          | Deploys the ECS Cluster and Service                                |
| `infrastructure-rds.tf`          | Provisions the relational database instance                        |
| `infrastructure-cloudwatch.tf`   | Sets up metrics, logs, and alerts                                  |
| `iam-ec2-nic-policy.tf`          | Grants ECS tasks IAM permission to attach network interfaces       |
| `lambda-rds-backup.tf`           | Defines a scheduled RDS snapshot Lambda function                   |

Terraform applies these modules in a declarative and dependency-aware manner, ensuring a reproducible and idempotent infrastructure state.

### 🖼️ Terraform Orchestration Diagram  
![Terraform Orchestration](path/to/terraform-relational-orchestration.png)

---

## 5. Monitoring, Logging & Alerts

| Component           | Functionality                                             |
|---------------------|-----------------------------------------------------------|
| **CloudWatch Logs** | Captures ECS task logs and service metrics                |
| **CloudWatch Alarms** | Triggers alerts on threshold breaches (e.g., CPU)      |
| **Email & SMS Alerts** | Sends notifications to administrator contact points   |

✅ ECS logs are streamed to CloudWatch  
✅ Alarm thresholds are configured (e.g., RDS CPU utilization > 80%)  
✅ Email and SMS notifications tested successfully  

---

## 6. Backup Strategy

| Tool                  | Functionality                                           |
|-----------------------|--------------------------------------------------------|
| **Lambda Function**   | Custom Python script creates timestamped RDS snapshots |
| **CloudWatch Events** | Triggers backup function on a scheduled interval       |
| **IAM Roles**         | Restricts access only to snapshot-related permissions  |

✅ Lambda tested and deployed with `lambda.zip`  
✅ Snapshots successfully appear in RDS backup console  
✅ Tags applied per snapshot for traceability  

---

## 7. Timeline and Milestones

| Phase                      | Description                                  | Status   |
|---------------------------|----------------------------------------------|----------|
| GitHub Actions Setup      | CI/CD pipeline with ECR integration          | ✅        |
| Terraform Module Design   | Define IaC structure and variable schema     | ✅        |
| Infrastructure Deployment | ECS, ALB, RDS, IAM                            | ✅        |
| Monitoring Integration    | CloudWatch logs and alarms                    | ✅        |
| Lambda Backup Integration | RDS snapshot automation                       | ✅        |
| Documentation             | Technical write-up and architectural diagrams | 🔄        |

---

## 8. Challenges and Solutions

- ❗ Managing complex IAM roles across services → Modularized policies by scope  
- ❗ Race conditions in Terraform ECR + ECS → Implemented `depends_on` blocks  
- ❗ Ensuring idempotency of ECS services → Utilized lifecycle `create_before_destroy`  
- ❗ Docker image not properly tagged → Implemented GitHub tag parsing logic  

---

## 9. Conclusion

The project successfully established a reliable, automated deployment pipeline using GitHub Actions and Terraform. Docker containers are securely built, tagged, stored, and deployed via ECS, with integrated monitoring and backup. The setup emphasizes modularity, scalability, and operational transparency—meeting production-readiness criteria.

---

## 10. Potential Future Enhancements

- Enable horizontal autoscaling on ECS task definitions  
- Implement multi-region failover for RDS  
- Add encryption at rest using KMS keys  
- Extend pipeline with Blue/Green deployment capabilities  
