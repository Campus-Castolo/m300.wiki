# 🌐 Network Topology – AWS Cloud Infrastructure

This document describes the logical and physical network topology of the Terraform-provisioned cloud environment, including subnet segmentation, security controls, and inter-service communication. It also includes placeholders for testing and validation artifacts.

---

## 1. Network Structure Overview

### 🧱 VPC Architecture

| Component          | CIDR Block        | Notes                                      |
|-------------------|-------------------|--------------------------------------------|
| VPC               | `10.0.0.0/16`     | Root network for all services              |
| Public Subnet(s)  | `10.0.1.0/24`     | Hosts ALB and ECS Fargate                  |
| Private Subnet(s) | `10.0.2.0/24`     | Hosts RDS instances only                   |
| Internet Gateway  | Attached          | Enables internet access for ALB & ECS      |
| NAT Gateway       | Not required      | ECS is publicly routable; RDS has no egress|

---

## 2. Service Connectivity Map

```mermaid
flowchart TD
    IGW[Internet Gateway] --> ALB[Application Load Balancer]
    ALB --> ECS[ECS Fargate - Public Subnets]
    ECS --> RDS[(RDS MySQL - Private Subnets)]
    ECS --> CloudWatch
    Lambda[Lambda Snapshot Automation] --> RDS
    CW[CloudWatch] --> Alarms
```

---

## 3. Security Groups & Traffic Rules

| SG Name           | Ingress From            | Ports           | Purpose                         |
|------------------|--------------------------|-----------------|---------------------------------|
| SG-ALB            | 0.0.0.0/0 (HTTP/HTTPS)   | 80, 443         | Public-facing Load Balancer    |
| SG-ECS            | SG-ALB                   | 80, 443         | Container access from ALB      |
| SG-RDS            | SG-ECS                   | 3306            | Database access from ECS only  |
| SG-Lambda         | AWS Services             | 443             | Secure access to AWS APIs      |

---

## 4. Connectivity Testing

### ✅ Application Load Balancer (ALB)

- URL: [`http://ecs-alb-729435232.eu-central-1.elb.amazonaws.com/`](http://ecs-alb-729435232.eu-central-1.elb.amazonaws.com/)
- Expected Output: WordPress homepage or 200 OK header.

```bash
curl -I http://ecs-alb-729435232.eu-central-1.elb.amazonaws.com/
```

📸 *Insert screenshot of browser output or terminal curl result here.*

---

### 🧪 ECS ↔ RDS Private Connectivity Test

```bash
# From within and EC2 Test Instance shell (via Exec or SSH-enabled task):
nc -vz <rds-endpoint> 3306
```

📸 *Insert screenshot or logs confirming successful connection.*

---

### 📡 Lambda ↔ RDS Snapshot Verification

- Review CloudWatch logs under `/aws/lambda/rds-backup`.
- Confirm snapshot creation message and timestamp.

📄 *Insert CloudWatch log snippet showing success message.*

---

## 5. Observability and Alerting

| Component             | Observability Setup                                      |
|----------------------|----------------------------------------------------------|
| ECS                  | Log group: `/ecs/wordpress`, 14-day retention            |
| RDS                  | CloudWatch metrics enabled (CPU, Connections, Storage)   |
| Alerts               | Triggered via `aws_cloudwatch_metric_alarm` → SNS Topic  |

📸 *Insert dashboard screenshot with ECS metrics + RDS stats.*

---

## ✅ Summary

| Layer               | Validation Method            | Status (Manual/Test/Planned) |
|---------------------|------------------------------|-------------------------------|
| ALB Public Access   | Browser / `curl`             | ✅                           |
| ECS ↔ RDS           | Shell Test (Netcat)          | ⏳ Placeholder               |
| Lambda ↔ RDS        | CloudWatch Log Verification  | ⏳ Placeholder               |
| Log Visibility      | CloudWatch Console           | ⏳ Placeholder               |
| Alerting            | SNS Notification Verification| ⏳ Placeholder               |
