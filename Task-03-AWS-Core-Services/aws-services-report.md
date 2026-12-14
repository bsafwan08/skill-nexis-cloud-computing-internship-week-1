# Task 03 – AWS Core Services Report

## Internship Details

- **Company:** Skill Nexis
- **Course:** Cloud Computing with AWS
- **Week:** 1
- **Task:** Explore Core AWS Services

## 1. Objective

The objective of this task is to understand four important AWS services: Amazon EC2, Amazon S3, Amazon RDS, and AWS Lambda.

This task covers their purpose, features, real-world applications, and basic exploration through the AWS Management Console.

---

## 2. Amazon EC2 (Elastic Compute Cloud)

### Introduction

Amazon EC2 is an AWS service that provides scalable virtual servers in the cloud.

It allows users to run applications without purchasing physical server hardware.

### Important Features

- Virtual machine instances.
- Multiple operating system options.
- Different instance types.
- Elastic Block Store (EBS).
- Security Groups.
- Auto Scaling.

### Real-World Applications

1. Website hosting.
2. Application hosting.
3. Development environments.
4. Backend API hosting.
5. Testing environments.

### Console Exploration

- Opened Amazon EC2 Console.
- Explored the Instances section.
- Checked the existing instance list.
- Observed instance type and instance state.

### Observation

An existing EC2 instance named `mine` was visible.

Its state was **Terminated**, and its instance type was `t3.micro`.

No new instance was launched during this initial exploration.

---

## 3. Amazon S3 (Simple Storage Service)

### Introduction

Amazon S3 is an object storage service used to store and retrieve files and data in the cloud.

### Important Features

- Object storage.
- Buckets.
- Versioning.
- Encryption.
- Bucket Policies.
- Lifecycle Management.
- Block Public Access.

### Real-World Applications

1. Image and video storage.
2. Application backups.
3. Static website hosting.
4. Document storage.
5. Log storage.
6. Data lakes.

### Important Concepts

| Concept | Description |
|---|---|
| Bucket | Container for storing objects |
| Object | File stored inside a bucket |
| Key | Unique object identifier |
| Versioning | Maintains multiple object versions |
| Bucket Policy | Controls bucket access |

### Console Exploration

- Opened Amazon S3 Console.
- Explored General Purpose Buckets.
- Checked the existing bucket list.
- Explored S3 storage and security options.

### Observation

No existing S3 buckets were found during the initial Task 03 exploration.

A bucket was created later as part of the separate IAM and S3 Mini Project.

---

## 4. Amazon RDS (Relational Database Service)

### Introduction

Amazon RDS is a managed relational database service that simplifies database deployment, operation, and maintenance.

It supports database engines such as PostgreSQL, MySQL, MariaDB, Oracle, and Microsoft SQL Server.

### Important Features

- Automated backups.
- Database snapshots.
- Multi-AZ deployments.
- Read Replicas.
- Monitoring.
- Encryption.
- Managed database maintenance.

### Real-World Applications

1. E-commerce applications.
2. Banking systems.
3. Student management systems.
4. Inventory management.
5. Business applications.

### PostgreSQL Integration

Amazon RDS supports PostgreSQL.

Developers can connect applications to an RDS PostgreSQL database using its endpoint and database credentials.

### Console Exploration

- Opened Amazon RDS Console.
- Explored the Databases section.
- Observed the database resource list.
- Explored available database configuration options.

### Observation

The RDS Databases page showed zero database resources in the Mumbai region.

No database instance was created during this exploration.

---

## 5. AWS Lambda

### Introduction

AWS Lambda is a serverless computing service that allows developers to execute code without managing underlying server infrastructure.

Lambda functions execute in response to events.

### Important Features

- Serverless execution.
- Event-driven architecture.
- Automatic scaling.
- Multiple programming language runtimes.
- Pay-per-use pricing model.

### Supported Programming Languages

- Python.
- Java.
- Node.js.
- .NET.
- Ruby.

### Real-World Applications

1. Image processing.
2. File processing.
3. Backend APIs.
4. Scheduled tasks.
5. Automated notifications.
6. Event-driven workflows.

### Console Exploration

- Opened AWS Lambda Console.
- Explored the Dashboard.
- Checked the functions list.
- Explored Event Source Mappings and available runtime options.

### Observation

The Lambda functions list was empty.

No Lambda function was created during this exploration.

---

## 6. Comparison of AWS Services

| Service | Purpose | Category |
|---|---|---|
| Amazon EC2 | Virtual servers | Compute |
| Amazon S3 | Object storage | Storage |
| Amazon RDS | Managed relational databases | Database |
| AWS Lambda | Serverless code execution | Compute |

---

## 7. Practical Completion Status

| Activity | Status |
|---|---|
| EC2 Theory | Completed |
| EC2 Console Exploration | Completed |
| S3 Theory | Completed |
| S3 Console Exploration | Completed |
| RDS Theory | Completed |
| RDS Console Exploration | Completed |
| Lambda Theory | Completed |
| Lambda Console Exploration | Completed |
| AWS Services Report | Completed |

---

## 8. Security and Cost Considerations

- Avoid unnecessary AWS resource creation.
- Check pricing before launching resources.
- Keep S3 buckets private by default.
- Follow IAM least-privilege principles.
- Enable encryption where appropriate.
- Monitor AWS resource usage.
- Remove unnecessary resources after practical exercises.

---

## 9. Learning Outcomes

After completing this task, I learned:

1. How Amazon EC2 provides virtual servers.
2. How Amazon S3 stores objects in buckets.
3. How Amazon RDS manages relational databases.
4. How AWS Lambda executes code without server management.
5. How to navigate the AWS Management Console.
6. How to identify existing AWS resources.
7. Why AWS security and cost management are important.

---

**Internship Company:** Skill Nexis  
**Course:** Cloud Computing with AWS  
**Week:** 1  
**Task:** 03 – Explore Core AWS Services