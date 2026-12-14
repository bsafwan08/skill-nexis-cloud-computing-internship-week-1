# Cloud Computing with AWS – Week 1

## Internship Information

- **Internship:** Skill Nexis
- **Course:** Cloud Computing with AWS
- **Week:** 1 – Introduction to Cloud Computing & AWS Basics
- **AWS Region Used:** Asia Pacific (Mumbai) – `ap-south-1`

## Overview

This repository contains my Week 1 internship learning, AWS practical exercises, implementation notes, screenshots, and mini project.

The main objective of this week was to understand cloud computing fundamentals, explore AWS services, configure IAM security, and perform basic hands-on activities using Amazon Web Services.

## Topics Covered

- Introduction to Cloud Computing
- Cloud Service Models: IaaS, PaaS, SaaS
- Cloud Deployment Models: Public, Private, Hybrid
- AWS Overview and Free Tier
- AWS Global Infrastructure: Regions and Availability Zones
- AWS Management Console
- Identity and Access Management (IAM)
- IAM Users, Groups, Roles, and Policies

## Assignments

### Task 01 – AWS Fundamentals

Learned the fundamentals of cloud computing, cloud service models, deployment models, and AWS.

**Documentation:** `Task-01-AWS-Fundamentals/notes.md`

### Task 02 – AWS Account and IAM

Explored AWS account security, IAM users, groups, roles, and permissions.

**Documentation:** `Task-02-AWS-Account-IAM/implementation.md`

### Task 03 – AWS Core Services

Explored the following AWS services:

- Amazon EC2 – Virtual servers in the cloud.
- Amazon S3 – Object storage service.
- Amazon RDS – Managed relational database service.
- AWS Lambda – Serverless computing service.

**Documentation:** `Task-03-AWS-Core-Services/aws-services-report.md`

### Task 04 – AWS Practical Exercises

Performed hands-on exercises involving AWS Regions, Availability Zones, EC2 instance launch, and basic Linux commands.

**Documentation:** `Task-04-AWS-Practice/practical-tasks.md`

## Mini Project – IAM & S3 Hands-On

### Project Objective

Create an IAM user with specific permissions, create an S3 bucket, upload static files, and configure and test public access using an S3 bucket policy.

### AWS Resources

| Resource | Name |
|---|---|
| IAM User | cloud-intern |
| IAM Group | S3-Interns |
| IAM Policy | S3-Internship-Limited-Access |
| S3 Bucket | skillnexis-week1-s3-08 |
| AWS Region | ap-south-1 |

### Activities Performed

- Created an IAM user and configured MFA.
- Created an IAM group and custom permissions policy.
- Created an S3 bucket.
- Uploaded HTML and CSS files.
- Configured a restricted public-read bucket policy for testing.
- Tested public access using a browser.
- Restored Block Public Access after testing.
- Logged in using the IAM user.
- Tested S3 viewing and upload permissions.

**Documentation:** `Mini-Project-IAM-S3/`

## Repository Structure

```text
skill-nexis-cloud-computing-internship-week-1/
│
├── README.md
├── screenshots/
│
├── Task-01-AWS-Fundamentals/
│   └── notes.md
│
├── Task-02-AWS-Account-IAM/
│   └── implementation.md
│
├── Task-03-AWS-Core-Services/
│   └── aws-services-report.md
│
├── Task-04-AWS-Practice/
│   └── practical-tasks.md
│
└── Mini-Project-IAM-S3/
    ├── README.md
    ├── iam-implementation.md
    ├── s3-implementation.md
    └── screenshots/
```

## Screenshots

Practical screenshots are stored in the `screenshots/` directory and the mini-project screenshots are stored in `Mini-Project-IAM-S3/screenshots/`.

## Security Practices

- Used IAM users instead of routine root-account access.
- Configured MFA.
- Followed least-privilege permission principles.
- Restricted public access after testing.
- Never upload AWS passwords, access keys, secret keys, private keys, or other confidential information to GitHub.

## Learning Outcome

Through these activities, I gained practical exposure to cloud computing concepts, AWS account management, IAM security, core AWS services, S3 bucket permissions, and basic EC2 operations.

---

**Repository:** Skill Nexis – Cloud Computing with AWS Internship  
**Week 1 Status:** Practical activities performed; documentation and final repository review in progress.