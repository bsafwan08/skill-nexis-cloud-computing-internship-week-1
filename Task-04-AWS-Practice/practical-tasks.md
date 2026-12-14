# Task 04 – AWS Practice Report

## Internship Details

- **Company:** Skill Nexis
- **Course:** Cloud Computing with AWS
- **Week:** 1
- **Task:** AWS Practical Exercises
- **AWS Region:** Asia Pacific (Mumbai) – `ap-south-1`

---

## 1. Objective

The objective of this task is to gain practical experience with AWS Regions, Availability Zones, Amazon EC2, and basic Linux commands.

The task also introduces secure resource configuration and AWS cost management.

---

## 2. Practical 1 – Explore AWS Regions and Availability Zones

### Introduction

An AWS Region is a geographical area where AWS provides cloud services.

Each Region contains multiple Availability Zones (AZs). Availability Zones are separate locations designed to provide fault tolerance and high availability.

### Steps Performed

1. Logged in to the AWS Management Console.
2. Selected the Mumbai Region.
3. Opened the AWS Region and Availability Zone information.
4. Explored the Availability Zones available in Mumbai.
5. Observed the Availability Zone IDs.

### Observation

The selected AWS Region was Mumbai (`ap-south-1`).

The following Availability Zones were observed:

| Availability Zone | Availability Zone ID |
|---|---|
| ap-south-1a | aps1-az1 |
| ap-south-1b | aps1-az3 |
| ap-south-1c | aps1-az2 |

### Screenshot

`task-04-availability-zones.png`

---

## 3. Practical 2 – Launch an Amazon EC2 Instance

### Introduction

Amazon EC2 provides virtual servers that allow users to run applications in the AWS Cloud.

### Configuration and Steps

1. Opened the Amazon EC2 Console.
2. Selected the Mumbai Region.
3. Started the Launch Instance process.
4. Selected an Ubuntu LTS operating system.
5. Selected an eligible small instance type.
6. Configured an SSH security group rule restricted to the user's IP address.
7. Configured storage using an 8 GiB General Purpose SSD (gp3) volume.
8. Reviewed the configuration and launched the instance.
9. Checked the instance state and status checks.

### Observation

The EC2 instance was successfully launched.

- **Operating System:** Ubuntu LTS
- **Storage:** 8 GiB gp3
- **SSH Access:** Restricted security group rule
- **Instance State:** Running during verification
- **Status Checks:** 3/3 passed

### Screenshots

- `task-04-ec2-instance-running.png`
- `task-04-ec2-instance-connecting.png`

---

## 4. Practical 3 – Basic Linux Commands on EC2

### Introduction

Linux is widely used for cloud servers because it is stable, flexible, and suitable for hosting applications.

### Commands Practised

| Command | Purpose |
|---|---|
| `whoami` | Displays the current logged-in username |
| `sudo apt update` | Updates the package information |
| `uname -a` | Displays Linux system information |
| `df -h` | Displays disk space usage in readable format |

### Learning Outcome

Practised basic Linux system-verification and package-management commands in the EC2 learning exercise.

### Screenshot

`task-04-ec2-linux-verification.png`

---

## 5. Practical 4 – AWS S3 Public Access Testing

### Introduction

Amazon S3 provides object storage. Bucket permissions and Block Public Access settings help control who can access stored objects.

### Steps Performed

1. Created an S3 bucket as part of the separate IAM and S3 Mini Project.
2. Uploaded `index.html` and `style.css`.
3. Temporarily configured public access for the required test files.
4. Added a bucket policy allowing public read access to those specific objects.
5. Opened the files in an Incognito browser window to test access.
6. Removed the temporary bucket policy after testing.
7. Restored Block All Public Access.

### Final Security State

- Block All Public Access: Enabled
- Bucket Policy: Removed
- Public access test: Completed
- Bucket returned to a private configuration.

### Screenshot

`task-04-s3-public-access-test.png`

---

## 6. Resource Cleanup

After completing the EC2 practical, the EC2 instance was terminated to avoid unnecessary resource usage.

**Cleanup note:** The instance termination was confirmed. The associated EBS volume cleanup was not independently verified and should be checked separately.

---

## 7. Security and Cost Considerations

- Restrict SSH access instead of allowing access from all IP addresses.
- Avoid leaving unused EC2 instances running.
- Review EBS volumes after terminating instances.
- Keep S3 Block Public Access enabled unless public access is specifically required.
- Remove temporary bucket policies after testing.
- Monitor AWS credits and resource usage.
- Review AWS billing to avoid unexpected charges.

---

## 8. Learning Outcomes

After completing this task, I learned:

1. How AWS Regions and Availability Zones are organised.
2. How to launch an Amazon EC2 instance.
3. How to configure basic EC2 security settings.
4. How to practise basic Linux commands.
5. How S3 public access and bucket policies work.
6. Why resource cleanup is important.
7. Why cloud security and cost monitoring matter.

---

## 9. Practical Completion Status

| Activity | Status |
|---|---|
| Explore AWS Regions | Completed |
| Explore Availability Zones | Completed |
| Launch EC2 Instance | Completed |
| EC2 Instance Status Checks | Completed |
| Basic Linux Commands | Practised |
| S3 Public Access Testing | Completed |
| EC2 Instance Termination | Completed |
| EBS Volume Cleanup Verification | Pending |
| Documentation | In Progress |

---

**Internship Company:** Skill Nexis  
**Course:** Cloud Computing with AWS  
**Week:** 1  
**Task:** 04 – AWS Practice