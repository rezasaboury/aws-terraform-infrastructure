# AWS Infrastructure Deployment with Terraform

This project demonstrates how to build and manage AWS infrastructure using Terraform.  
The goal is to create a simple, modular, and reusable cloud environment following Infrastructure as Code (IaC) principles.

---

## Overview

The infrastructure includes:

- VPC with public and private subnets
- Internet Gateway and routing configuration
- Security Group for controlled access
- EC2 instance running a basic web server
- IAM Role and Instance Profile
- S3 bucket for storage

The setup is designed to be simple but reflects real-world cloud architecture concepts.

---

## Architecture

The architecture consists of:

- A VPC with CIDR block `10.0.0.0/16`
- One public subnet for internet-facing resources
- One private subnet for internal use
- EC2 instance deployed in the public subnet
- Security group allowing SSH (22) and HTTP (80)

*(You can add a diagram in /diagrams folder later)*

---

## Technologies Used

- AWS (EC2, S3, VPC, IAM, CloudWatch)
- Terraform
- Linux (Amazon Linux)
- Git

---

## Project Structure
aws-terraform-infrastructure/
├── main.tf
├── variables.tf
├── outputs.tf
├── provider.tf
├── terraform.tfvars.example
├── README.md
└── diagrams/


---

## How to Use

### 1. Clone the repository
git clone https://github.com/YOUR-USERNAME/aws-terraform-infrastructure.git

cd aws-terraform-infrastructure


### 2. Configure AWS credentials

```aws configure```

### 3. Initialize Terraform
```terraform init```


### 4. Validate configuration
```terraform validate```

### 5. Plan deployment
```terraform plan```

### 6. Apply infrastructure
```terraform apply```

Type `yes` when prompted.

---

## Testing

After deployment, Terraform will output a `website_url`.

Open it in your browser:

```http://<EC2-PUBLIC-IP>```

You should see:

Hello from AWS CloudOps Terraform Project


---

## Cleanup

To avoid AWS costs, destroy all resources:

```terraform destroy```

---

## What I Learned

- How to design AWS infrastructure using Terraform
- Working with VPC, subnets, and networking basics
- Creating reusable Terraform modules and configurations
- Automating infrastructure deployment
- Basic troubleshooting of cloud resources

---

## Future Improvements

- Add private EC2 with NAT Gateway
- Add Load Balancer (ALB)
- Improve security (restrict SSH access)
- Add monitoring dashboards
- Integrate CI/CD pipeline

---

## Author

Reza Sabouri  
AWS Cloud / CloudOps Engineer (Projects)
