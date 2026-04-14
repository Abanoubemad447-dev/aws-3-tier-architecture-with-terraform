# AWS 3-Tier Architecture With Terraform

This project demonstrates how to deploy a **highly available and scalable 3-tier web architecture on AWS using Terraform**.

---

## 🏗️ Architecture Overview

This architecture follows the standard 3-tier pattern:

- **Presentation Tier** → Application Load Balancer (ALB)
- **Application Tier** → EC2 instances (Frontend & Backend) with Auto Scaling
- **Data Tier** → Amazon RDS (Primary & Replica)

---

## 📷 Architecture Diagram

![Architecture](./architecture.png)

---

## 🚀 Technologies Used

- **AWS Services**
  - VPC
  - Subnets (Public & Private)
  - Internet Gateway
  - NAT Gateway
  - Application Load Balancer (External & Internal)
  - EC2 (Frontend & Backend)
  - Auto Scaling Group (ASG)
  - RDS (Primary & Secondary DB)
  - Bastion Host (Jump Box)
  - CloudWatch
  - Secrets Manager

- **Infrastructure as Code**
  - Terraform

---

## 🧱 Architecture Details

### 🌐 Networking
- Custom VPC with multiple subnets across **2 Availability Zones**
- Public subnets for:
  - Load Balancer
  - NAT Gateway
  - Bastion Host
- Private subnets for:
  - Application servers
  - Database layer

---

### ⚖️ Load Balancing
- **External ALB** → routes traffic from users to frontend EC2
- **Internal ALB** → routes traffic from frontend to backend EC2

---

### 🔁 Auto Scaling
- Frontend and Backend instances are deployed using **Auto Scaling Groups**
- Ensures:
  - High availability
  - Fault tolerance
  - Scalability

---

### 🗄️ Database Layer
- Amazon RDS deployed in private subnets
- **Primary DB + Read Replica**
- Multi-AZ setup for high availability

---

### 🔐 Security
- Private subnets for app and DB layers
- Bastion host for secure SSH access
- Security groups controlling traffic between tiers

---

### 📊 Monitoring
- AWS CloudWatch for logs and metrics
- AWS Secrets Manager for managing sensitive data

---

## ⚙️ How to Deploy

### 1. Clone the repository
```bash
git clone https://github.com/Abanoubemad447-dev/aws-3-tier-architecture-with-terraform.git
cd aws-3-tier-architecture-with-terraform
