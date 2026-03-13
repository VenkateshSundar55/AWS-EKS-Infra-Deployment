# AWS-EKS-Infra-Deployment
AWS EKS Infrastructure deployment using Terraform

Overview

This repository contains Terraform Infrastructure as Code (IaC) to provision and manage an AWS EKS (Elastic Kubernetes Service) cluster along with the required AWS VPC networking components.

The infrastructure is designed using a modular Terraform architecture to ensure scalability, reusability, and maintainability.

The Terraform remote state is securely stored in Amazon S3, with DynamoDB used for state locking to prevent concurrent modifications.

=====================================================================================

Architecture

The infrastructure provisions the following AWS resources:
- AWS VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- AWS EKS Cluster
- EKS Managed Node Groups

The setup follows best practices for running Kubernetes workloads in AWS, with worker nodes deployed in private subnets for better security.

=====================================================================================

Project Structure

```
AWS-EKS-INFRA-DEPLOYMENT
│
├── backend
│   ├── main.tf
│   └── output.tf
│
├── modules
│   │
│   ├── eks
│   │   ├── main.tf
│   │   ├── output.tf
│   │   └── variables.tf
│   │
│   └── vpc
│       ├── main.tf
│       ├── output.tf
│       └── variables.tf
│
├── main.tf
├── variables.tf
├── output.tf
└── README.md
```

=====================================================================================

Remote State Configuration

Terraform state is stored remotely using:
- Amazon S3 – State file storage
- DynamoDB – State locking mechanism

This ensures:
- Safe state management
- Collaboration across teams
- Prevention of concurrent infrastructure changes

=====================================================================================

Prerequisites

Before running this project, ensure you have the following installed:
- Terraform (>= 1.x)
- AWS CLI (aws configure)
- kubectl
- AWS account with appropriate IAM permissions

=====================================================================================

Deployment Steps
1. Clone the repository
```
git clone https://github.com/VenkateshSundar55/AWS-EKS-Infra-Deployment.git
cd terraform-eks-infra
```

2. Initialize Terraform
```
terraform init
```

3. Validate the configuration
```
terraform validate
```

4. Plan the infrastructure
```
terraform plan
```

5. Deploy the infrastructure
```
terraform apply
```

=====================================================================================

Technologies Used
```
- Terraform
- AWS EKS
- AWS VPC
- Amazon S3
- DynamoDB
- Infrastructure as Code (IaC)
```