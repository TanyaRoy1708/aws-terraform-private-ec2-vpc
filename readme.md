# AWS Infrastructure Provisioning Using Terraform

## Overview
This project demonstrates provisioning a **production-style AWS infrastructure** using Terraform.
The focus is on secure networking, private EC2 deployment, and Infrastructure as Code (IaC) best practices
commonly used by DevOps and Cloud engineers.

The infrastructure is designed to place EC2 instances in **private subnets** while allowing **controlled outbound internet access** via a NAT Gateway.

---

## Architecture
- Virtual Private Cloud (VPC)
- Public and private subnets
- Internet Gateway for public subnet
- NAT Gateway for private subnet outbound access
- EC2 instances deployed in private subnets
- Security Groups for network access control
- IAM roles with least-privilege permissions
- Access to EC2 via AWS Systems Manager (SSM) (no SSH keys)

---

## Technologies Used
- **Terraform**
- **AWS VPC**
- **AWS EC2**
- **IAM**
- **Security Groups**
- **NAT Gateway**
- **AWS Systems Manager (SSM)**

---

## Key Features
- Secure network segmentation using public and private subnets
- EC2 instances without public IP addresses
- Controlled outbound internet access via NAT Gateway
- IAM role-based access instead of SSH key pairs
- Fully automated infrastructure provisioning using Terraform
- Network connectivity validation from private subnets

---

## Prerequisites
- AWS account
- Terraform installed
- AWS CLI configured with appropriate permissions
- IAM permissions to create VPC, EC2, IAM, and networking resources

---

## Project Structure
```text
.
├── provider.tf
├── variables.tf
├── outputs.tf
├── vpc.tf
├── subnets.tf
├── internet_gateway.tf
├── nat_gateway.tf
├── route_tables.tf
├── security_groups.tf
├── iam.tf
├── ec2.tf
├── terraform.tfvars.example
├── .gitignore
└── README.md
```
## How to Deploy
```bash
terraform init
terraform plan
terraform apply
```
## How to Test
1. Connect to the EC2 instance using AWS Systems Manager (Session Manager).
2. Run:
```bash
curl https://google.com
```
