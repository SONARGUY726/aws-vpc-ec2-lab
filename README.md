# AWS 3-Tier Web Application using EC2, RDS, and ALB

## Project Overview
This project demonstrates how to deploy a highly available 3-tier web application in AWS using:

- Amazon VPC
- Public and private subnets across multiple Availability Zones
- Amazon EC2 for the application tier
- Amazon RDS for the database tier
- Application Load Balancer (ALB) for traffic distribution
- Security Groups and routing for network segmentation

The purpose of this lab is to demonstrate cloud architecture, networking, compute, database integration, and security best practices in a production-style AWS deployment.

---

## Architecture
### Components
- **Web Tier**: Internet-facing Application Load Balancer
- **Application Tier**: EC2 instances in private subnets
- **Database Tier**: Amazon RDS in private database subnets
- **Networking**: VPC, route tables, Internet Gateway, NAT Gateway
- **Security**: Security groups and private subnet isolation

### High-Level Traffic Flow
1. User sends request to the ALB
2. ALB forwards traffic to healthy EC2 instances in the target group
3. EC2 application connects privately to Amazon RDS
4. RDS returns data to the application
5. ALB sends the response back to the client

---

## Objectives
- Build a secure 3-tier AWS architecture
- Practice subnetting and route table configuration
- Deploy EC2 instances in private subnets
- Connect an application to Amazon RDS
- Configure an ALB with target groups and health checks
- Understand high availability and least-privilege network design

---

## AWS Services Used
- Amazon VPC
- Amazon EC2
- Amazon RDS
- Elastic Load Balancing (Application Load Balancer)
- Amazon CloudWatch
- AWS IAM
- AWS CloudTrail

## Author
Charles Thomas  
GitHub: [SONARGUY726](https://github.com/SONARGUY726)

---

## Repository Structure
```text
aws-3tier-web-application-ec2-rds-alb/
│
├── README.md
├── architecture-diagram/
│   └── aws-3tier-architecture.png
├── screenshots/
│   ├── 01-vpc.png
│   ├── 02-subnets.png
│   ├── 03-route-tables.png
│   ├── 04-security-groups.png
│   ├── 05-ec2-instances.png
│   ├── 06-rds-instance.png
│   ├── 07-target-group.png
│   ├── 08-alb.png
│   └── 09-application-working.png
├── app/
│   └── sample-app-files
└── docs/
    ├── deployment-steps.md
    ├── troubleshooting.md
    └── lessons-learned.md

## Author
Charles Thomas  
GitHub: [SONARGUY726](https://github.com/SONARGUY726)
