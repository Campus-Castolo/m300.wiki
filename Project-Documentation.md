# Project Concept – Autonomous Cloud-Based Application Deployment Utilizing GitHub Actions and AWS Infrastructure

## 1. Project Objective and Delimitation

### 🌟 Objective

This initiative seeks to establish a robust, automated pipeline for deploying a containerized WordPress application, employing an infrastructure-as-code paradigm through the orchestration of GitHub Actions, Docker, Amazon Web Services (AWS), and Terraform. The operational trigger is a push event to the primary GitHub repository branch, which subsequently initiates a CI/CD workflow. This pipeline performs a semantic versioning–based Docker image build, pushes the resultant artifact to AWS Elastic Container Registry (ECR), and invokes Terraform to instantiate and configure the requisite AWS infrastructure. The resultant state is a production-grade application stack, resilient and modular by design.

### 📦 Scope of Work

✅ Implementation of CI/CD via GitHub Actions  
✅ Semantic tagging of Docker images using Git metadata  
✅ Secure container registry interactions with AWS ECR  
✅ Declarative infrastructure provisioning via Terraform  
✅ Deployment of compute workloads using ECS Fargate  
✅ Provisioning of managed database services using Amazon RDS  
✅ Integration of observability features via Amazon CloudWatch  
✅ Traffic distribution and fault tolerance through ALB  
✅ Scheduled data persistence using AWS Lambda for RDS snapshot automation  

---

## 2. Cloud Architecture (Amazon Web Services)

![image](https://github.com/user-attachments/assets/94affc83-6c14-41f4-b5b7-ab062d7e91e0)

### ☁️ Core AWS Services Utilized

| Component            | Functional Role                                                 |
|----------------------|------------------------------------------------------------------|
| ECS Fargate          | Executes the Dockerized WordPress workload                      |
| ECR                  | Central repository for storing and versioning container images  |
| RDS MySQL            | Relational database engine for application persistence          |
| ALB                  | Application-level routing and load distribution                 |
| Lambda + CloudWatch  | Orchestration of periodic backups and system observability      |
| VPC + Security Groups| Logical network isolation and security enforcement mechanisms   |

> This architecture is designed for resilience, modularity, and scalability. The use of managed services offloads operational complexity while allowing fine-grained control over security and availability configurations.

---

## 3. Continuous Integration and Deployment Pipeline

![image](https://github.com/user-attachments/assets/40aac22c-6d22-498c-8b10-747df708a9aa)

### 📝 GitHub Actions Workflow Overview

| Stage                | Description                                                         |
|----------------------|----------------------------------------------------------------------|
| Repository Trigger   | Git-based event detection (push to main) initiates the deployment sequence |
| Docker Image Build   | Constructs a semantically versioned container image                 |
| ECR Upload           | Authenticates and uploads the Docker image to AWS ECR              |
| Infrastructure Apply | Executes terraform apply to provision and update cloud resources   |

---

## 4. Declarative Infrastructure via Terraform

![image](https://github.com/user-attachments/assets/d054fbf5-9297-49f2-bd56-194e26fe1bae)

### 🔧 Key Infrastructure Modules and Definitions

| File                        | Functional Contribution                                                |
|-----------------------------|------------------------------------------------------------------------|
| `infrastructure-ecs.tf`     | Defines container orchestration logic for ECS Fargate                 |
| `infrastructure-rds.tf`     | Configures a scalable, secure MySQL instance using RDS                |
| `infrastructure-alb.tf`     | Articulates load balancer logic and listener configurations           |
| `infrastructure-vpc.tf`     | Constructs the foundational network layout                            |
| `infrastructure-sec.tf`     | Enforces access policies through granular security groups             |
| `infrastructure-cloudwatch.tf` | Defines observability via logging and metric collection           |
| `lambda-rds-backup.tf`      | Establishes scheduled Lambda invocations for RDS snapshots            |
| `iam-ec2-nic-policy.tf`     | Specifies IAM policies for EC2 networking interface control           |

### 🔄 Role of Terraform in Orchestration

Terraform serves as the declarative control plane that enables consistent, repeatable, and modular deployment of infrastructure-as-code (IaC) artifacts. The orchestration begins with `variables.tf`, which serves as the contract for input variables—defining types, constraints, descriptions, and in certain cases, default values.

The actual values for these variables are provisioned in the `terraform.tfvars` file, which acts as a runtime configuration source and often contains credentials, ARNs, resource names, and IDs.

The `provider.tf` file is pivotal in binding the Terraform runtime to its external dependencies. It not only specifies the AWS provider but leverages interpolated variables to authenticate sessions and define targeted environments.

Once providers are configured, downstream modules—represented by infrastructure files—are instantiated. Terraform’s orchestration engine ensures resource dependency resolution via DAG (Directed Acyclic Graph) analysis, enforces idempotency, and permits dry-run planning (`terraform plan`). This layered composition promotes reusability, security, and integration with DevOps practices.

---

## 5. Monitoring, Observability, and Backup Automation

### 🔍 Instrumentation and Data Integrity

| Component          | Purpose and Functional Role                                      |
|--------------------|------------------------------------------------------------------|
| Amazon CloudWatch  | Centralizes telemetry, including logs and performance metrics    |
| AWS Lambda         | Implements scheduled database snapshots for resilience           |
| IAM Role Configs   | Facilitates secure and scoped service-to-service authentication  |

### 📅 Operational Readiness

✅ Visualization dashboards deployed for ECS and RDS  
✅ Lambda scheduled events function as intended  
✅ CloudWatch alarms and metrics embedded in infrastructure-as-code templates  

---

## 6. System Topology and Visual Summary

![image](https://github.com/user-attachments/assets/4eb8afc6-7c76-4b5c-b4ab-3d10c3149d31)

---

## 7. Project Milestones and Progress Tracking

| Development Phase     | Operational Focus                                | Completion Status |
|------------------------|--------------------------------------------------|--------------------|
| CI/CD Integration      | Workflow definition within GitHub Actions       | ✅                  |
| Container Registry     | Docker image lifecycle and ECR interaction      | ✅                  |
| Infrastructure Provision | Terraform modules: VPC, ECS, RDS, etc.       | ✅                  |
| Observability & Backup | Integration of CloudWatch and Lambda automation | ✅                  |
| System Validation      | Comprehensive test of end-to-end infrastructure | ✅                  |
| Documentation Delivery | Finalization of reports and instructional material | ⏳               |

---

## 8. Technical Constraints and Considerations

- ❗ Management of fine-grained IAM policies across diverse AWS services  
- ❗ Remote state configuration and Terraform lifecycle governance  
- ❗ Synchronization of semantic versioning across Git, Docker, and Terraform artifacts  
- ❗ Debugging and scheduling constraints related to Lambda-based backup automation  

---

## 9. Synthesis and Evaluation

This project underscores the efficacy of codified, event-driven infrastructure deployments within modern cloud-native paradigms. By integrating container lifecycle automation with declarative provisioning, the solution delivers high availability, scalability, and observability out of the box. Operational concerns such as data durability, release governance, and resource allocation are systematically addressed. The architecture is well-suited for production workloads, particularly those adhering to DevOps and GitOps principles.

---

## 10. Prospective Enhancements

- Implement autoscaling policies for ECS services based on CloudWatch metrics  
- Introduce CloudFront as a content delivery layer to enhance latency performance  
- Integrate AWS WAF to provide HTTP-layer security controls  
- Expand backup strategy with restoration workflows for RDS  
- Develop environment-specific configurations (development, staging, production)  
