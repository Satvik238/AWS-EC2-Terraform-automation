# AWS EC2 & Nginx Automation with Terraform

Automated deployment of an AWS EC2 instance running Nginx in `eu-central-1` (Frankfurt) using Terraform.

## What This Project Creates
- AWS Key Pair for SSH access
- Security Group allowing HTTP (80) and SSH (22)
- `t3.micro` EC2 instance configured via `user_data` to install and start Nginx
- Terraform outputs displaying the instance Public IP and Public DNS

## Prerequisites
- [Terraform](https://developer.hashicorp.com/terraform/downloads) installed
- AWS CLI configured (`aws configure`)
- Local SSH key pair generated (`ssh-keygen -f terra-key-ec2`)

## Usage
```bash
terraform init
terraform plan
terraform apply
